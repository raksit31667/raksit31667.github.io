---
layout: post
title: "เก็บตกปัญหาที่เจอระหว่าง migrate workload autoscaling solution สำหรับ backend API ใน Kubernetes"
date: 2026-11-01
tags: [gitops, argocd, kubernetes, datadog]
---

blog ที่แล้วเราเล่าถึงการ migrate จาก HPA มาเป็น DatadogPodAutoscaler (DPA) ที่ถูก maintain ด้วย ArgoCD จนได้ ApplicationSet config หน้าตาแบบนี้

```yaml
syncPolicy:
  syncOptions:
    - RespectIgnoreDifferences=true
    - ServerSideApply=true

ignoreDifferences:
  - group: apps
    kind: Deployment
    managedFieldsManagers:
      - datadog-cluster-agent
```

ฝั่ง Deployment ทุกอย่างทำงานตามที่ตั้งใจไว้เลยครับ คือไม่มีอาการ pod scale-in กลับไปพร้อมกับ DPA autocsale ได้อย่างถูกต้อง แต่หลังจากเปลี่ยนไปไม่นานก็มีอาการแปลก ๆ โผล่มาที่ resource อีกกลุ่มที่ไม่เกี่ยวกับ DPA เลย นั่นคือ **Gateway API resources** (Gateway, HTTPRoute, LoadBalancerConfiguration)  

ขอบอกไว้ก่อนว่าตอนนี้ **ไม่ใช่ความผิดของ DPA** ครับ ต้นเหตุคือ sync option 2 ตัวที่เราเปิดไว้เพื่อรองรับ DPA ซึ่งมันมีผลกับทุก resource ใน Application ไม่ใช่แค่ Deployment

## เหตุการณ์แรกคือ Gateway resources OutOfSync ทั้งที่ไม่มีใครแก้อะไร

พอเปิด `ServerSideApply=true` ArgoCD (ตอนนั้นเป็น v2.8.2) ก็เริ่มขึ้น OutOfSync ที่ Gateway กับ HTTPRoute (resource ที่ใช้ในการกำหนด routing rule ใน backend API เพื่อให้ไป sync บน listener rule ใน AWS Application Load Balancer อีกทีผ่าน [controller](https://kubernetes-sigs.github.io/aws-load-balancer-controller/latest/guide/gateway/gateway/)) ทั้งที่ไม่มีใครไปแก้ manifest เลย สาเหตุคือ [Gateway API](https://kubernetes.io/docs/concepts/services-networking/gateway/) เป็น CRD และ CRD สามารถกำหนด **default value** ใน schema ได้ เวลาเราเขียน manifest แบบนี้

```yaml
backendRefs:
- name: foo
  port: 80
```

API server จะเติมค่า default ให้เองตอนบันทึก ทำให้ live state กลายเป็นแบบนี้

```yaml
backendRefs:
- group: ""
  kind: Service
  name: foo
  port: 80
  weight: 1
```

ความหมายเหมือนกันทุกประการ แต่ Git เขียนไว้สั้นกว่าที่ cluster เก็บจริง ArgoCD เลยมองว่าไม่ตรงกัน  

ผลที่ตามมาคือ deployment job ใน GitHub Actions workflow ของเรามีขั้นตอน `argocd app wait` ซึ่งรอจน app เป็น Synced พอ app ไม่มีวัน Synced pipeline ก็ค้างอยู่ตรงนั้น ไปไม่ถึง smoke test หรือ job ถัด ๆ ไปสักที ปรากฎว่า developer เริ่มบ่นว่าทำไม deployment job มันค้างวะ  

ตอนนั้น v2.8.2 ยังไม่มี server-side diff ทางแก้ชั่วคราวที่ทำได้คือเพิ่ม `ignoreDifferences` ด้วย jq สำหรับ field ที่โดนเติม default เข้าไปใน ApplicationSet ทุกตัวที่ใช้ SSA

```yaml
- group: gateway.networking.k8s.io
  kind: HTTPRoute
  jqPathExpressions:
    - .spec.parentRefs[].group | select(. == "gateway.networking.k8s.io")
    - .spec.parentRefs[].kind | select(. == "Gateway")
    - .spec.rules[].backendRefs[].group | select(. == "")
    - .spec.rules[].backendRefs[].kind | select(. == "Service")
    - .spec.rules[].backendRefs[].weight | select(. == 1)
```

app กลับมา Synced pipeline ก็เดินต่อได้ จบ... ที่เราคิดว่าจบนะ

## เหตุการณ์ต่อมาคือ Gateway resources OutOfSync ทั้งที่มีการแก้ไข file นั้น ๆ

วันหนึ่งทีม developer merge PR ที่เพิ่ม rule ใหม่ เข้าไปใน `HTTPRoute` ของ production แล้วกด sync ผลคือ

- ArgoCD บอกว่า **sync succeeded**
- แต่ app ยังเป็น **OutOfSync** อยู่
- Diff บอกว่า rule นี้ **มีใน Git แต่ไม่มีใน cluster**
- กด sync ซ้ำอีกกี่รอบ ก็สำเร็จทุกรอบ แต่ rule ไม่ขึ้นสักที

เปิด live manifest ดูก็เจอว่า rule ของ HTTPRoute ไม่ขยับเลย แปลว่า spec ไม่เคยเปลี่ยนจริง ๆ สุดท้ายแก้ปัญหาทำให้มัน sync ได้สำเร็จจริง ๆ คือ **untick "Respect Ignore Differences"** ตอนกด sync  

จากเหตุการณ์สองอย่างนี้ทำให้เราตั้งคำถามว่าแล้ว option ตัวนี้ไปทำอะไรกับ resource ของเรา

## RespectIgnoreDifferences ทำงานยังไงกันแน่

blog ที่แล้วเราอธิบายไว้ว่า `RespectIgnoreDifferences=true` เปลี่ยนความหมายของ `ignoreDifferences` จาก

> "เวลาคำนวณว่า OutOfSync หรือไม่ อย่าเอา field นี้มาคิด"

เป็น

> "ในระหว่างการ sync จริง ๆ อย่าเอา field นี้มา sync"

ถ้าไปอ่าน documentation ของ ArgoCD หรือดูจาก source code ([controller/sync.go](https://github.com/argoproj/argo-cd/blob/master/controller/sync.go)) จะเห็นว่าวิธีที่มัน "ไม่เอา field นี้มา sync" คือจะไม่ copy ค่าของ field ที่ถูก ignore จาก live state มาใส่ใน manifest ก่อนส่งไป apply ซึ่งทำแบบนี้

1. เอา live object มาตัด field ที่ ignore ออก
2. คำนวณ patch จาก output ข้อ 1 กลับไปเป็น live object จริง ตั้งใจให้ patch มีแค่ field ที่ ignore
3. เอา patch นี้ไปแปะทับ manifest จาก Git แล้วค่อย apply

อ่านดูก็ไม่มีปัญหา แต่จุดสำคัญอยู่ที่ ชนิดของ patch ครับ

- **Built-in resource** อย่าง `Deployment` ทาง ArgoCD จะใช้ [strategic merge patch](https://kubernetes.io/docs/tasks/manage-kubernetes-objects/update-api-object-kubectl-patch/#use-a-strategic-merge-patch-to-update-a-deployment) ซึ่งรู้ว่า `containers` ต้อง merge กันด้วย `name` เลยแก้ได้ทีละ item ใน list
- **CRD** อย่าง `HTTPRoute`, `Gateway` ทาง ArgoCD ไม่มีข้อมูลนี้ เลยใช้ [JSON merge patch (RFC 7386)](https://kubernetes.io/docs/tasks/manage-kubernetes-objects/update-api-object-kubectl-patch/#use-a-json-merge-patch-to-update-a-deployment) แทน ซึ่ง **แก้ list ทีละ item ไม่ได้ ทำได้อย่างเดียวคือแทนทั้ง list**

### ตัวอย่าง

สมมติเรา ignore field `w` ที่อยู่ใน list

live object จริงหน้าตาแบบนี้
```yaml
items:
- {name: a, w: 1}
- {name: b, w: 1}
```

เอา live object มาตัด field ที่ ignore ออก จะได้
```yaml
items:
- {name: a}
- {name: b}
```

patch ที่ได้จาก JSON merge patch เขียนว่า "ใส่ `w` ใน item ที่ 2" ไม่ได้ เลยต้องยกทั้ง list มา

```yaml
items:
- {name: a, w: 1}
- {name: b, w: 1}
```

ทีนี้ถ้าใน Git เราเพิ่ม item `c` เข้าไป

```yaml
items:
- {name: a}
- {name: b}
- {name: c}   # ของใหม่
```

พอเอา patch ไปแปะทับ list ทั้งก้อนก็ถูกแทนด้วยของจาก live ทำให้ **`c` หายไปเฉย ๆ** ArgoCD apply สิ่งที่หน้าตาเหมือน live เป๊ะ ไม่มีอะไรเปลี่ยน แล้วก็ report ว่า sync สำเร็จ  

ของจริงก็เป็นแบบนี้เลยครับ jq rules ของเราชี้เข้าไปใน `.spec.parentRefs[]` ซึ่งเป็น list ของ CRD ทั้งคู่ ทุกครั้งที่ sync ทั้ง list `rules` จาก Git จึงถูกแทนด้วย `rules` จาก live rule ใหม่เลยไม่มีวันไปถึง cluster

> **สรุปแบบรวบรัดตัดตอน:** ถ้าเปิด `RespectIgnoreDifferences` แล้วมี ignore rule อยู่ใน list ของ CRD list นั้นจะถูกแช่แข็งไว้ที่ค่าใน live จะเพิ่ม ลบ หรือแก้อะไรใน list ก็ไม่ไปถึง cluster และ ArgoCD ไม่บอกเราด้วย

## ทางแก้ชั่วคราว

ระหว่างรอแก้ที่ต้นเหตุ เราประกาศให้ทุกทีมทำแบบนี้ ถ้า pipeline ค้างที่ ArgoCD นานเกิน 5 นาที แล้ว app เป็น Healthy แต่ OutOfSync

1. ดู App Diff ว่าต่างกันที่ HTTPRoute, Gateway หรือ LoadBalancerConfiguration
2. กด Sync โดย **untick Respect Ignore Differences**

คำถามคือแล้ว

> ทำไมไม่ปิด `RespectIgnoreDifferences` ไปเลยล่ะ

เพราะ `RespectIgnoreDifferences` มันยังเป็นตัวที่กันไม่ให้ ArgoCD เอาค่าจาก Git ไปทับ replicas กับ resources ที่ DPA ตั้งไว้ ถ้าปิดก็ย้อนกลับไปเจอปัญหา ping-pong ใน blog ที่แล้วเลย

## ทางแก้จริงคือ ให้ API server คำนวณ diff เอง

ปัญหาทั้งหมดในเรื่องนี้มาจากสาเหตุเดียว คือ ArgoCD คำนวณ diff เองฝั่ง client โดยไม่รู้ว่า API server จะเติม default อะไรให้บ้าง เราเลยต้องเขียน jq rules มาปิดตาข้างนึง แล้ว jq rules พวกนั้นก็ไปลุ้นว่าจะ merge JSON ผ่าน `RespectIgnoreDifferences` จนกลายเป็น bug  

พอ ArgoCD อัปเกรดเป็น v2.10.9 เราก็ใช้ **Server-side diff** ได้ หลักการของมันคือ แทนที่ ArgoCD จะเดาเองว่า apply แล้วจะได้หน้าตาแบบไหน มันจะส่ง manifest ไปให้ API server ทำ **dry-run apply** ด้วย field manager ของตัวเอง แล้วเอาผลลัพธ์มาเทียบกับ live  

ผลลัพธ์ของ dry-run ผ่าน logic จริงของ API server มาครบทุกอย่าง ทั้ง CRD default และ field ownership ใน `managedFields` เพราะฉะนั้น

- Default field ที่ API server เติมให้ ไม่ถูกนับเป็น diff อีกแล้ว
- jq rules ของ Gateway API resources ไม่จำเป็นอีกต่อไป เลยลบทิ้งได้
- พอไม่มี ignore rule อยู่ใน list ของ CRD แล้ว `RespectIgnoreDifferences` ก็ไม่มีอะไรให้ copy และไม่มี list ไหนโดนแช่แข็ง

config สุดท้ายต่อ ApplicationSet หน้าตาแบบนี้ครับ

```yaml
template:
  metadata:
    name: '{{cluster}}-<service>'
    annotations:
      argocd.argoproj.io/compare-options: ServerSideDiff=true
  spec:
    ignoreDifferences:
      - group: apps
        kind: Deployment
        managedFieldsManagers:
          - datadog-cluster-agent   # DPA เป็นเจ้าของ field เหล่านี้
    syncPolicy:
      syncOptions:
        - RespectIgnoreDifferences=true   # ยังจำเป็นสำหรับ DPA
        - ServerSideApply=true
```

เทียบก่อนกับหลังแก้

| | ก่อน | หลัง |
|---|---|---|
| ใครคำนวณ diff | ArgoCD เดาเองฝั่ง client | API server (dry-run apply) |
| Default ของ CRD | ขึ้นเป็น diff เลยต้องมี jq rules | ไม่ขึ้นเป็น diff |
| jq rules ของ Gateway API | 7 rules ใน ApplicationSet ทุกตัว | ลบออกหมด |
| แก้ HTTPRoute rules แล้ว sync | ถูกทิ้งเงียบ ๆ | ขึ้น cluster ตามปกติ |
| ignore rule ของ DPA | มี | ยังมีเหมือนเดิม |

ข้อควรรู้ก่อนเปิดใช้ server-side diff มี 2 ข้อ

- Server-side diff ใน v2.10 ยังเป็น **beta** อยู่ ควรลองกับ app ใน environment ล่าง ๆ ก่อนถ้ามี
- ArgoCD ต้องยิง dry-run ไปที่ API server ตอนคำนวณ diff ภาระของ API server จึงเพิ่มขึ้นบ้าง ถ้ามี app เยอะ ๆ หรือ sync บ่อย ๆ ควร monitor ไว้

## สรุป
blog ที่แล้วเราสรุปไว้ว่า โจทย์จริงไม่ใช่การเปลี่ยน autoscaler แต่เป็น **การออกแบบ ownership ของ Kubernetes object ที่มีหลายระบบเข้ามาเขียน** รอบนี้ก็เป็นเรื่องเดียวกันครับ แค่เพิ่มผู้เล่นอีกตัวที่เราลืมนับไป นั่นคือ **API server เอง** ที่คอยเติม default ให้ทุก object

สิ่งที่ได้เรียนรู้จากรอบนี้

- **ignore rule ที่ชี้เข้าไปใน list ของ CRD อันตราย** เพราะ JSON merge patch แทนทั้ง list
- **"Sync succeeded" != "เปลี่ยนแล้ว"** ถ้าสงสัยให้ดูที่ live object จริง ๆ
- **อย่าเดา diff เองถ้าให้ API server คำนวณได้** jq rules ที่เขียนเพื่อตามแก้ default ทีละ field นั้นเปราะบาง และสุดท้ายมันกลายเป็นต้นเหตุของ bug ที่หายากกว่าปัญหาเดิมซะอีก

## References
- [Argo CD: Diff Strategies (Server-Side Diff)](https://argo-cd.readthedocs.io/en/stable/user-guide/diff-strategies/)
- [Argo CD: Sync Options (RespectIgnoreDifferences)](https://argo-cd.readthedocs.io/en/stable/user-guide/sync-options/)
- [Kubernetes: Server-Side Apply](https://kubernetes.io/docs/reference/using-api/server-side-apply/)
- [RFC 7386: JSON Merge Patch](https://www.rfc-editor.org/rfc/rfc7386)
