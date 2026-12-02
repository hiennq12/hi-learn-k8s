# Lộ trình học Kubernetes

> Xuất phát: chưa dùng Docker, Linux cơ bản. Mục tiêu: deploy app Go → CKAD → CKA → DevOps/SRE → viết operator.
> Nhịp độ: >10h/tuần, ~6–8 tháng. Máy: Mac (local) + VPS.
>
> Cách dùng: tick `[x]` khi xong, commit mỗi tuần. Mỗi giai đoạn có thư mục riêng (`00-linux-net/`, `01-docker/`...) với `NOTES.md` ghi lại điều đã hiểu + lỗi đã gặp. Chỉ sang giai đoạn sau khi đạt **"Xong khi"**.

## Tiến độ

| # | Giai đoạn | Thời gian | Máy | Bắt đầu | Xong |
|---|---|---|---|---|---|
| 0 | Linux + networking | 2–3 tuần | VPS | | |
| 1 | Docker | 2–3 tuần | Mac | | |
| 2 | K8s căn bản | 4–5 tuần | Mac (kind) | | |
| 3 | CKAD | 3–4 tuần | Mac | | |
| 4 | Quản trị cluster + CKA | 5–6 tuần | VPS | | |
| 5 | DevOps tooling | 4–6 tuần | VPS | | |
| 6 | K8s internals + operator | 4+ tuần | Mac | | |

---

## 0. Linux + networking — `00-linux-net/`

Lý do: phần lớn lỗi k8s thực chất là lỗi Linux/network.

**Linux**
- [ ] Process, PID, signal: khác nhau giữa `SIGTERM` và `SIGKILL`; `ps`, `top`, `kill`
- [ ] systemd: viết unit file, `systemctl`, `journalctl -u`
- [ ] User/group, quyền file (`chmod`, `chown`), `sudo`
- [ ] Biến môi trường, `/proc/<pid>/` (environ, fd, status)
- [ ] Package manager (`apt`), SSH key, `scp`/`rsync`

**Networking**
- [ ] IP, subnet/CIDR (tính được `10.0.0.0/24` có bao nhiêu IP), private vs public IP
- [ ] Port, TCP vs UDP, `ss -tlnp`, `nc`
- [ ] DNS: `dig`, `/etc/hosts`, `/etc/resolv.conf`, các loại record A/CNAME
- [ ] HTTP: method, status code, header; `curl -v`
- [ ] TLS cơ bản: certificate, CA, vì sao HTTPS tin được
- [ ] NAT, firewall (`ufw`), khái niệm iptables

**Bài tập**
- [ ] Viết app Go: `/healthz`, `/hello`, đọc config từ env (`PORT`, `GREETING`), shutdown êm khi nhận SIGTERM → để ở `app/`
- [ ] Chạy app trên VPS bằng systemd (tự restart khi crash)
- [ ] Đặt nginx reverse proxy phía trước
- [ ] Gắn domain + HTTPS bằng Let's Encrypt (certbot)

**Xong khi:** tự giải thích được một request đi từ trình duyệt → DNS → VPS → nginx → app Go, và tự debug được khi một bước hỏng.

---

## 1. Docker — `01-docker/`

- [ ] Cài OrbStack (hoặc Docker Desktop) trên Mac
- [ ] Image vs container; `docker run/ps/logs/exec/stop/rm`
- [ ] Dockerfile: `FROM`, `COPY`, `RUN`, `CMD` vs `ENTRYPOINT`, `.dockerignore`
- [ ] Layer và cache: vì sao `COPY go.mod` trước `COPY .`
- [ ] Multi-stage build; base `scratch` / `distroless`
- [ ] Volume và bind mount
- [ ] Network: bridge, container gọi nhau bằng tên
- [ ] Registry: tag, push lên GHCR
- [ ] docker-compose
- [ ] Container thực chất là gì: namespace + cgroup (đọc khái niệm)

**Bài tập**
- [ ] Image app Go < 20MB, chạy bằng user non-root
- [ ] App thêm kết nối Postgres (vd. endpoint `/visits` đếm lượt truy cập)
- [ ] `compose.yaml`: app + Postgres + volume giữ data
- [ ] Push image lên `ghcr.io/hiennq12/...`

**Xong khi:** `docker compose up` trên máy mới là chạy được toàn bộ; giải thích được vì sao container stop trong 10s hay ngay lập tức (liên quan SIGTERM).

---

## 2. K8s căn bản — `02-k8s-basics/`

Tư duy cốt lõi: k8s là **declarative** — bạn khai báo trạng thái mong muốn, controller liên tục kéo trạng thái thực tế về đó.

**Môi trường**
- [ ] Cài `kubectl`, `kind`, `k9s` (tùy chọn); tạo cluster kind nhiều node

**Kiến thức (theo thứ tự)**
- [ ] Kiến trúc: api-server, etcd, scheduler, controller-manager, kubelet, kube-proxy, container runtime
- [ ] kubectl: `get/describe/logs/exec/apply/delete`, `-o yaml`, `kubectl explain`, context/namespace
- [ ] Pod: lifecycle, restartPolicy, đọc được `CrashLoopBackOff`, `ImagePullBackOff`
- [ ] ReplicaSet → Deployment: rolling update, `rollout undo`, `maxSurge/maxUnavailable`
- [ ] Service: ClusterIP, NodePort, LoadBalancer; label selector; Endpoints
- [ ] DNS nội bộ: `svc.namespace.svc.cluster.local`
- [ ] ConfigMap, Secret (env và mount file); Secret chỉ là base64, không phải mã hóa
- [ ] Probe: liveness, readiness, startup — khác nhau thế nào
- [ ] Resource requests/limits, QoS class, OOMKilled
- [ ] Volume, PV/PVC, StorageClass
- [ ] Ingress + ingress controller (ingress-nginx)
- [ ] Namespace, Job/CronJob, DaemonSet, StatefulSet

**Bài tập** (viết YAML bằng tay, chưa dùng Helm)
- [ ] Deploy app Go lên kind: Deployment 3 replica + Service
- [ ] Config qua ConfigMap, mật khẩu DB qua Secret
- [ ] Postgres bằng StatefulSet + PVC; xóa pod, data vẫn còn
- [ ] Probe đúng: readiness fail khi mất DB
- [ ] Ingress truy cập từ Mac qua `hello.localhost`
- [ ] Rolling update sang version mới không mất request (test bằng vòng lặp `curl`)
- [ ] Cố tình làm hỏng (sai image, sai port, thiếu Secret, limit quá thấp) rồi tự debug → ghi vào `NOTES.md`

**Xong khi:** dựng lại toàn bộ từ cluster trống bằng `kubectl apply -f 02-k8s-basics/` và giải thích được từng dòng YAML.

---

## 3. CKAD — `03-ckad/`

- [ ] Đọc curriculum CKAD mới nhất trên trang CNCF
- [ ] Multi-container pod: sidecar, init container
- [ ] SecurityContext, ServiceAccount
- [ ] NetworkPolicy
- [ ] Deployment strategy: blue/green, canary (bằng label/Service)
- [ ] Helm cơ bản (dùng chart có sẵn)
- [ ] Probes, resource, quota/LimitRange

**Luyện tốc độ**
- [ ] Alias `k=kubectl`, bật autocomplete
- [ ] Tạo YAML nhanh: `k run/create ... --dry-run=client -o yaml > x.yaml`
- [ ] vim cơ bản: sửa YAML, indent, copy/paste
- [ ] Tìm docs nhanh trên kubernetes.io (được mở khi thi)
- [ ] Làm lab trên killercoda / KodeKloud
- [ ] Đăng ký thi; làm 2 lượt killer.sh (khó hơn đề thật)

**Xong khi:** đậu CKAD.

---

## 4. Quản trị cluster + CKA — `04-cluster-admin/`

- [ ] Dựng cluster bằng **kubeadm** trên VPS (≥2 CPU, 2GB RAM/node; 1 VPS thì single-node + gỡ taint control-plane)
- [ ] Cài CNI (Calico hoặc Cilium); hiểu pod-to-pod, pod-to-service, kube-proxy + iptables
- [ ] Static pod, manifest control plane ở `/etc/kubernetes/manifests`
- [ ] Backup + restore etcd
- [ ] Nâng cấp cluster một minor version
- [ ] RBAC: Role/ClusterRole/Binding; tạo user bằng certificate
- [ ] Scheduling: taint/toleration, affinity, nodeSelector, `drain/cordon`
- [ ] Troubleshoot: kubelet chết, node NotReady, control plane hỏng, DNS hỏng
- [ ] (Nên làm) **Kubernetes the Hard Way**
- [ ] Đọc curriculum CKA; killer.sh 2 lượt; thi

**Xong khi:** đậu CKA; tự restore được cluster từ snapshot etcd.

---

## 5. DevOps tooling — `05-devops/`

- [ ] Helm: tự viết chart cho app Go
- [ ] Kustomize: overlay dev/prod
- [ ] GitHub Actions: test → build image → push GHCR
- [ ] ArgoCD trên VPS: sync từ repo này (GitOps)
- [ ] ingress-nginx + cert-manager: HTTPS tự động
- [ ] Prometheus + Grafana; app Go expose `/metrics` (`prometheus/client_golang`)
- [ ] Loki (log), alert cơ bản
- [ ] HPA: autoscale theo CPU, load test bằng `hey`/`k6`
- [ ] Quản lý secret: Sealed Secrets hoặc External Secrets

**Xong khi:** push code → app tự build, tự deploy lên VPS qua ArgoCD, có dashboard và alert.

---

## 6. K8s internals + operator — `06-operator/`

- [ ] API machinery: GVK/GVR, resourceVersion, watch
- [ ] `client-go`: list/watch pod bằng Go
- [ ] Informer, workqueue, reconcile loop, level-triggered vs edge-triggered
- [ ] CRD
- [ ] kubebuilder / controller-runtime
- [ ] Owner reference, finalizer, status subresource
- [ ] Test bằng envtest

**Bài tập**
- [ ] CRD `GoApp` (image, replicas, host) → operator tự tạo Deployment + Service + Ingress
- [ ] Cập nhật `status` phản ánh số pod ready
- [ ] Deploy operator lên cluster VPS

**Xong khi:** sửa `GoApp` → cluster tự hội tụ về đúng trạng thái; giải thích được vòng reconcile.

---

## Tài liệu

- **Chính:** [kubernetes.io/docs](https://kubernetes.io/docs/) (Concepts + Tasks)
- **Sách:** *Kubernetes in Action* 2nd ed. (giai đoạn 2–4), *Programming Kubernetes* (giai đoạn 6)
- **Lab:** killercoda.com, KodeKloud, killer.sh (kèm khi mua thi)
- **Hard way:** github.com/kelseyhightower/kubernetes-the-hard-way
- **Operator:** book.kubebuilder.io
