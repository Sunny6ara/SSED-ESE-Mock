# TaskFlow (SSED-ESE-Mock) - Execution Progress

Repository: https://github.com/Sunny6ara/SSED-ESE-Mock (fork, branch `main`)
Working copy: `C:\Users\HP\Desktop\MOCKSSED\repo`
Local CLI tools: `C:\Users\HP\Desktop\MOCKSSED\tools` (jq, helm, terraform, minikube, promtool)

## Lab status

| Lab | Status | Verification | Commit | Pushed |
| :--- | :--- | :--- | :--- | :--- |
| Lab 1 - Docker Compose + Nginx | DONE | 9/9 PASS | a500478 | yes |
| Lab 2 - Local registry + VirtualBox VM | DONE | 5/5 PASS | pending commit | no |
| Lab 3 - Terraform | PENDING | - | - | - |
| Lab 4 - Kubernetes | PENDING | - | - | - |
| Lab 5 - Helm | PENDING | - | - | - |
| Lab 6 - Prometheus + Grafana | PENDING | - | - | - |

## Environment notes

- Docker Desktop is running. Local registry `local-registry` on `localhost:5000` holds `ssed-frontend:1.0.0` and `ssed-backend:1.0.0`.
- Lab 1 stack is running: `ssed-frontend` (port 80), `ssed-backend`, `ssed-postgres`, `ssed-redis` on network `repo_app-net`.
- Host port 3000 was held by an unrelated pre-existing container `mse-2-ssed-evening-backend-1` (project `C:\Users\HP\Desktop\MSE-2-SSED-Evening`). It was stopped (NOT deleted) before this correction was given, because it made Lab 1 TC1.7 fail and blocks Lab 6 Grafana port 3000. Restore with `docker start mse-2-ssed-evening-backend-1` (this re-occupies port 3000).
- WSL2 Ubuntu was tried for Lab 2, then rejected per user correction. The WSL Ubuntu packages installed during that attempt remain; no WSL containers are used by any lab.
- Lab 2 VM: VirtualBox 7.2.14 (already installed) + Ubuntu 24.04 cloud image OVA.
  - NIC1: NAT (internet), MAC 08:00:27:aa:bb:01
  - NIC2: Host-Only 192.168.56.150/24, MAC 08:00:27:aa:bb:02
  - SSH key: `C:\Users\HP\.ssh\ssed_vm_key`, user `ubuntu`

## Pending manual actions

- Lab 2 VM uses a dedicated VirtualBox network and needs no admin rights.
- GitHub push uses the stored Git credential manager entry for Sunny6ara.
