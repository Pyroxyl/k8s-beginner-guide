# Kubernetes 初學者完整教學指南

一份詳細的、初學者友善的 Kubernetes 學習指南，包含 11 章節的完整教程。

## 目錄

- [第 1 章：基礎概念](#第-1-章基礎概念)
- [第 2 章：準備環境](#第-2-章準備環境)
- [第 3 章：部署第一個應用 - Nginx](#第-3-章部署第一個應用---nginx)
- [第 4 章：理解 Services 和網路](#第-4-章理解-services-和網路)
- [第 5 章：部署有狀態應用 - PostgreSQL](#第-5-章部署有狀態應用---postgresql)
- [第 6 章：部署快取層 - Redis](#第-6-章部署快取層---redis)
- [第 7 章：容器偵錯和日誌](#第-7-章容器偵錯和日誌)
- [第 8 章：實踐 - 完整部署工作流](#第-8-章實踐---完整部署工作流)
- [第 9 章：進階實踐](#第-9-章進階實踐)
- [第 10 章：理解資源消耗](#第-10-章理解資源消耗)
- [第 11 章：下一步學習路線](#第-11-章下一步學習路線)

---

# 第 1 章：基礎概念

Kubernetes 的核心是由幾個基本概念組成的。這一章將介紹 5 個最重要的基礎概念，幫助你理解 Kubernetes 的運作方式。

## 1.1 容器（Container）

### 什麼是容器？

容器是一個輕量級的、自包含的可執行程序包，包含了應用程式運行所需的一切：
- 應用程式程式碼
- 運行時環境（Runtime）
- 系統工具和庫
- 環境變數和配置

### 容器的特點

- **隔離性**：每個容器都是獨立的，不會互相影響
- **輕量級**：比虛擬機小得多，啟動速度快
- **可移植性**：在任何地方都能以相同的方式運行
- **一致性**：開發環境和生產環境保持一致

### 容器與虛擬機的區別

```
虛擬機：                    容器：
├─ 主機操作系統            ├─ 主機操作系統
├─ Hypervisor              ├─ Docker/容器運行時
├─ 客機作業系統 #1         ├─ 應用程式 #1
├─ 應用程式 #1             ├─ 應用程式 #2
├─ 客機作業系統 #2         └─ 應用程式 #3
├─ 應用程式 #2
└─ ...
```

容器共享主機操作系統核心，所以更加輕量級。

## 1.2 鏡像（Image）和容器的關係

### 什麼是鏡像？

鏡像（Image）是一個**讀取専用的模板**，用於創建容器。可以把鏡像看作是「藍圖」或「快照」。

### 鏡像 vs 容器

```
鏡像：                  容器：
- 靜態的               - 動態的，執行中的
- 讀取専用             - 有自己的可寫層
- 可重複使用           - 是鏡像的實例化
- 存儲在磁盤上         - 在內存中運行
- 例如：nginx:latest   - 例如：運行中的 Nginx 進程
```

### 鏡像的分層結構

鏡像由多個層（Layer）組成，每一層代表一組特定的更改。這使得鏡像高效且可重複使用。

```
Nginx 鏡像的結構：
層 4：Nginx 配置 (可寫層 - 容器時才有)
層 3：Nginx 應用程式
層 2：基礎系統庫
層 1：基礎操作系統（Ubuntu、Alpine 等）
```

### 常見的鏡像來源

- **Docker Hub**：最大的公開鏡像倉庫
  - `nginx:latest` — Nginx 官方鏡像
  - `postgres:latest` — PostgreSQL 官方鏡像
  - `redis:latest` — Redis 官方鏡像

## 1.3 Pod（容器運行單位）

### 什麼是 Pod？

Pod 是 Kubernetes 中**最小的可部署單位**。它是一個或多個容器的組合，這些容器一起運行。

### Pod 的特點

- **單一或多個容器**：通常一個 Pod 包含一個容器，但可以包含多個密切相關的容器
- **共享網路命名空間**：Pod 內的所有容器共享同一個 IP 地址和網路
- **短暫性**：Pod 是臨時的，可以隨時被創建和銷毀
- **共享存儲**：Pod 內的容器可以共享存儲卷

### Pod 的網路特性

```
Pod 內部通信：
容器 A (localhost:8080) ──┐
                          ├─ 共享 IP: 10.0.0.5
容器 B (localhost:9000) ──┘

Pod 之間通信：
Pod A (IP: 10.0.0.5) ←→ Pod B (IP: 10.0.0.6)
```

### Pod 的生命週期

```
創建 → 啟動 → 運行中 → 終止 → 刪除

如果 Pod 崩潰，Kubernetes 不會自動重啟它
（這就是為什麼我們需要 Deployments 來管理 Pods）
```

## 1.4 Deployment（應用管理）

### 什麼是 Deployment？

Deployment 是一個**控制器**，用於管理 Pods 的創建、更新和擴展。它確保始終有指定數量的 Pod 副本在運行。

### 為什麼需要 Deployment？

直接創建 Pods 有問題：
- ❌ Pod 崩潰時不會自動重啟
- ❌ 無法輕鬆擴展（增加或減少副本數）
- ❌ 更新應用時需要手動刪除舊 Pod
- ❌ 無法進行滾動更新（Rolling Update）

使用 Deployment 的優勢：
- ✅ 自動重啟失敗的 Pod
- ✅ 簡單的擴展和縮放
- ✅ 零停機更新
- ✅ 自動回滾到前一版本

### Deployment 的結構

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment          # Deployment 的名稱
spec:
  replicas: 1                      # 運行 1 個 Pod 副本
  selector:
    matchLabels:
      app: nginx                   # 選擇標籤為 app=nginx 的 Pod
  template:                        # Pod 模板
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx                # 容器名稱
        image: nginx:latest        # 使用的鏡像
        ports:
        - containerPort: 80        # 容器監聽的端口
```

### Deployment 的工作流程

```
1. 創建 Deployment
   └─ Kubernetes 根據 template 創建 ReplicaSet
      └─ ReplicaSet 創建指定數量的 Pod
         └─ Pod 啟動容器

2. Pod 失敗時
   └─ ReplicaSet 檢測到失敗
      └─ 自動創建新的 Pod 來替代

3. 更新應用時
   └─ 逐個替換 Pod（滾動更新）
      └─ 保持服務可用
```

## 1.5 Service（服務發現和負載均衡）

### 什麼是 Service？

Service 是一個**抽象層**，為訪問 Pods 提供穩定的端點。由於 Pods 是臨時的（會被創建和銷毀），Service 提供了一個不變的方式來訪問應用。

### Service 的角色

```
外部客戶端
     │
     ↓
Service（穩定的 IP 和名稱）
     │
     ├─ 負載均衡流量
     │
     ├──→ Pod 1 (可能失敗，被替換)
     ├──→ Pod 2 (可能失敗，被替換)
     └──→ Pod 3 (可能失敗，被替換)
```

### Service 的三種類型

#### 1. ClusterIP（預設）
- 僅在集群內部可訪問
- Pods 可以通過 Service 名稱相互通信
- 例如：`postgres-deployment` 服務

#### 2. NodePort
- 在每個節點上公開一個靜態端口
- 可從集群外部訪問
- 端口範圍：30000-32767
- 例如：Nginx 暴露在 NodePort 32173

#### 3. LoadBalancer
- 在雲環境中創建外部負載均衡器
- 本地 Minikube 中不常用

### Service 選擇器（Selector）

Service 使用**標籤選擇器**來找到應該路由流量的 Pods。

```yaml
Service 定義：
spec:
  selector:
    app: nginx              # 選擇所有標籤為 app=nginx 的 Pod

Pod 定義：
metadata:
  labels:
    app: nginx              # Pod 有匹配的標籤
```

### Service 的發現方式

Kubernetes 提供了多種訪問 Service 的方式：

```bash
# 1. DNS 名稱（推薦）
postgres-deployment          # 短名稱
postgres-deployment.default  # 完整名稱

# 2. IP 地址
10.0.0.100                   # Service 的固定 IP

# 3. Port Forward（本地開發）
kubectl port-forward svc/postgres-deployment 5432:5432
```

---

# 第 2 章：準備環境

在開始實踐之前，我們需要在 M2 Mac 上安裝和配置 Minikube。本章將指導你完成整個設置過程。

## 2.1 系統需求檢查

### 你的系統配置

- **機器**：M2 Mac
- **記憶體**：16GB RAM（足夠用於本教程）
- **儲存空間**：至少 10GB 可用空間
- **容器運行時**：OrbStack（已安裝）

## 2.2 安裝 Minikube

### 步驟 1：透過 Homebrew 安裝 Minikube

```bash
# 安裝 Minikube
brew install minikube

# 驗證安裝
minikube version
```

### 步驟 2：安裝 kubectl

```bash
# 安裝 kubectl
brew install kubectl

# 驗證安裝
kubectl version --client
```

### 步驟 3：配置 Minikube 驅動程式

對於 M2 Mac，推薦使用 OrbStack 或 Docker 作為驅動程式：

```bash
# 檢查可用驅動程式
minikube config view
```

## 2.3 啟動 Minikube 集群

### 初次啟動（推薦配置）

```bash
# 為 M2 Mac 啟動 Minikube，分配 8 個 CPU 和 7.8GB 記憶體
minikube start --cpus=8 --memory=7800 --driver=docker

# 等待集群啟動（通常需要 1-2 分鐘）
```

### 驗證集群狀態

```bash
# 檢查 Minikube 狀態
minikube status

# 預期輸出：
# minikube
# type: Control Plane
# host: Running
# kubelet: Running
# apiserver: Running

# 查看集群信息
kubectl cluster-info

# 查看節點
kubectl get nodes

# 預期輸出：
# NAME       STATUS   ROLES           AGE   VERSION
# minikube   Ready    control-plane   Xm    v1.XX.X
```

## 2.4 基本配置

### 設置上下文（Context）

```bash
# 檢查當前上下文
kubectl config current-context

# 查看所有上下文
kubectl config get-contexts
```

### 設置命名空間

```bash
# 查看命名空間
kubectl get namespaces

# 設置預設命名空間為 default
kubectl config set-context --current --namespace=default

# 驗證
kubectl config view
```

## 2.5 驗證環境設置

### 完整驗證檢查清單

```bash
# 1. Minikube 運行中
minikube status

# 2. kubectl 已連接
kubectl cluster-info

# 3. 可以列出節點
kubectl get nodes

# 4. 可以列出 Pods
kubectl get pods --all-namespaces

# 5. 可以訪問 Minikube 儀表板（可選）
minikube dashboard
```

### 常見問題

**問題：Minikube 啟動失敗**

解決方案：
```bash
# 重置 Minikube
minikube delete

# 重新啟動
minikube start --cpus=8 --memory=7800 --driver=docker
```

**問題：kubectl 無法連接**

解決方案：
```bash
# 重置 kubectl 配置
kubectl config delete-context minikube
kubectl config delete-cluster minikube

# 重新啟動 Minikube
minikube start
```

---

# 第 3 章：部署第一個應用 - Nginx

現在環境已經準備好，我們將部署第一個應用：Nginx 網頁伺服器。這將幫助你理解 Deployments 和 Services 的實際工作方式。

## 3.1 理解 Nginx Deployment

### 查看 nginx-deployment.yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 1
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:latest
        ports:
        - containerPort: 80
```

### 配置詳解

| 字段 | 說明 |
|------|------|
| `apiVersion: apps/v1` | 使用 Kubernetes Apps API 版本 1 |
| `kind: Deployment` | 資源類型是 Deployment |
| `name: nginx-deployment` | Deployment 的名稱 |
| `replicas: 1` | 始終維持 1 個 Pod 副本運行 |
| `matchLabels: app: nginx` | 管理標籤為 `app=nginx` 的 Pods |
| `image: nginx:latest` | 使用最新版本的官方 Nginx 鏡像 |
| `containerPort: 80` | 容器監聽 HTTP 標準端口 80 |

## 3.2 部署 Nginx

### 步驟 1：應用 Deployment

```bash
# 應用 Nginx Deployment
kubectl apply -f deployments/nginx-deployment.yaml

# 預期輸出：
# deployment.apps/nginx-deployment created
```

### 步驟 2：驗證部署

```bash
# 查看 Deployment
kubectl get deployment nginx-deployment

# 預期輸出：
# NAME               READY   UP-TO-DATE   AVAILABLE   AGE
# nginx-deployment   1/1     1            1           10s

# 查看 Pod
kubectl get pods

# 預期輸出：
# NAME                              READY   STATUS    RESTARTS   AGE
# nginx-deployment-[hash]-[random]   1/1     Running   0          10s

# 獲取 Pod 的詳細信息
kubectl describe deployment nginx-deployment
```

### 步驟 3：查看 Nginx 容器

```bash
# 進入 Nginx 容器的 shell
kubectl exec -it deployment/nginx-deployment -- /bin/sh

# 在容器內執行命令
ls /                           # 查看文件系統
cd /usr/share/nginx/html      # Nginx 默認網頁目錄
ls -la                          # 列出文件

# 查看預設頁面
cat index.html

# 退出容器
exit
```

## 3.3 暴露 Service

### 創建 NodePort Service

```bash
# 暴露 Deployment 為 NodePort Service
kubectl expose deployment nginx-deployment \
  --type=NodePort \
  --port=80 \
  --target-port=80 \
  --name=nginx-service

# 預期輸出：
# service/nginx-service exposed
```

### 驗證 Service

```bash
# 查看 Service
kubectl get svc

# 預期輸出：
# NAME            TYPE       CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE
# nginx-service   NodePort   10.X.X.X        <none>        80:32173/TCP   5s

# 獲取 Service 的詳細信息
kubectl describe svc nginx-service
```

### 獲取 Nginx 的訪問 URL

```bash
# 透過 Minikube 取得 Service URL
minikube service nginx-service

# 或者手動構建 URL
echo "http://$(minikube ip):32173"
```

## 3.4 訪問 Nginx

### 方法 1：透過瀏覽器

```bash
# 在終端中打開瀏覽器
minikube service nginx-service

# 或手動在瀏覽器中訪問：
# http://<minikube-ip>:32173
```

### 方法 2：使用 curl 命令

```bash
# 獲取 Minikube IP
MINIKUBE_IP=$(minikube ip)
echo $MINIKUBE_IP

# 測試連接
curl http://$MINIKUBE_IP:32173

# 預期輸出：HTML 頁面內容
```

### 方法 3：在容器內測試

```bash
# 在 Nginx 容器內測試自己
kubectl exec deployment/nginx-deployment -- curl localhost:80

# 預期輸出：Nginx 歡迎頁面 HTML
```

## 3.5 實踐練習

### 練習 1：擴展 Nginx 副本

```bash
# 擴展到 3 個副本
kubectl scale deployment nginx-deployment --replicas=3

# 驗證
kubectl get pods

# 預期：3 個 nginx 容器運行
```

### 練習 2：刪除 Pod 並觀察自動恢復

```bash
# 列出所有 Pods
kubectl get pods

# 刪除一個 Pod
kubectl delete pod <pod-name>

# 立即查看 Pods
kubectl get pods

# 預期：Deployment 會自動創建新的 Pod 來替代被刪除的
```

### 練習 3：查看 Deployment 事件

```bash
# 查看 Deployment 的完整歷史
kubectl describe deployment nginx-deployment

# 查看最近的事件
kubectl get events --sort-by='.lastTimestamp'
```

---

# 第 4 章：理解 Services 和網路

Services 是 Kubernetes 中最重要的概念之一。本章深入探討 Services 如何工作以及不同類型的 Services。

## 4.1 Services 的作用

### 為什麼需要 Services？

考慮這個場景：
- Deployment 創建了 3 個 Nginx Pods
- 每個 Pod 有自己的 IP 地址（例如：10.0.0.5, 10.0.0.6, 10.0.0.7）
- 如果一個 Pod 失敗，Deployment 創建一個新的 Pod（新 IP）
- 其他應用如何知道去哪裡連接 Nginx？

**答案**：使用 Service！

Service 提供：
- ✅ 穩定的 IP 地址（即使 Pods 變化）
- ✅ 穩定的 DNS 名稱（例如：nginx-service）
- ✅ 自動負載均衡到後端 Pods
- ✅ 服務發現

## 4.2 Service 內部工作原理

### 流量路由流程

```
客戶端請求
    │
    ↓
Service (IP: 10.0.0.100, 端口: 80)
    │
    ├─ iptables 規則
    │
    ↓
選擇後端 Pod (輪轉、隨機等)
    │
    ├─ Pod 1 (10.0.0.5:80)
    ├─ Pod 2 (10.0.0.6:80)
    └─ Pod 3 (10.0.0.7:80)
```

### Endpoints（端點）

Service 通過 Endpoints 對象知道哪些 Pods 可用：

```bash
# 查看 Service 的 Endpoints
kubectl get endpoints nginx-service

# 預期輸出：
# NAME            ENDPOINTS                              AGE
# nginx-service   10.0.1.2,10.0.1.3,10.0.1.4            10m
```

## 4.3 Port 相關的概念

理解 port、targetPort 和 containerPort 之間的區別至關重要。

### Port 映射層次

```
外部客戶端
    │
    ├─ 訪問 Service IP:port (80)
    │
Service
    │
    ├─ targetPort: 容器暴露的端口 (80)
    │
Pod
    │
    └─ containerPort: 容器內監聽的端口 (80)
```

### 實際例子

```yaml
# Service 定義
apiVersion: v1
kind: Service
metadata:
  name: my-service
spec:
  ports:
  - port: 8080           # 外部訪問的端口
    targetPort: 80       # 容器暴露的端口
    protocol: TCP
  selector:
    app: my-app

# Deployment 定義
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
spec:
  template:
    spec:
      containers:
      - name: my-app
        image: my-app:latest
        ports:
        - containerPort: 80  # 容器內監聽的端口
```

訪問流程：
```
客戶端 → Service:8080 → 容器:80 (localhost:80)
```

## 4.4 Service 類型詳解

### ClusterIP（預設，內部服務）

```bash
# 查看當前的 ClusterIP Service
kubectl get svc

# 創建 ClusterIP Service（如果還沒有）
kubectl expose deployment postgres-deployment --type=ClusterIP --port=5432
```

特點：
- 僅在集群內可訪問
- 其他 Pods 可以通過名稱訪問：`postgres-deployment:5432`
- 無法從外部訪問

測試內部連接：
```bash
# 從一個 Pod 內測試連接
kubectl exec deployment/nginx-deployment -- nc -zv postgres-deployment 5432

# 預期輸出：
# postgres-deployment 5432 (postgresql) open
```

### NodePort（外部服務）

我們已經為 Nginx 創建了 NodePort Service：

```bash
# 查看 NodePort Service
kubectl get svc nginx-service

# 預期輸出：
# NAME            TYPE       CLUSTER-IP     EXTERNAL-IP   PORT(S)        AGE
# nginx-service   NodePort   10.X.X.X       <none>        80:32173/TCP   5m
```

特點：
- 在集群的每個節點上開放一個靜態端口（30000-32767）
- 可從外部訪問
- 格式：`<NodeIP>:<NodePort>`

訪問方式：
```bash
# 方式 1：透過 Minikube 幫助函數
minikube service nginx-service

# 方式 2：手動訪問
curl http://$(minikube ip):32173
```

### LoadBalancer（雲環境）

```bash
# 語法（在 Minikube 中也可以創建，但不會有真實的外部負載均衡器）
kubectl expose deployment <name> --type=LoadBalancer --port=80
```

特點：
- 在雲環境中自動配置外部負載均衡器
- Minikube 可以模擬但不會真實分配
- 用於生產環境

## 4.5 DNS 和服務發現

### Kubernetes 內置 DNS

每個 Service 都可以通過 DNS 名稱訪問：

```
短名稱：service-name
完整名稱：service-name.namespace.svc.cluster.local
```

### 實踐：測試 DNS

```bash
# 從 Nginx 容器測試 DNS 解析
kubectl exec deployment/nginx-deployment -- nslookup postgres-deployment

# 預期輸出：
# Server:		10.X.X.X
# Address:	10.X.X.X#53
#
# Name:	postgres-deployment.default.svc.cluster.local
# Address: 10.X.X.X
```

### 容器到容器通信

```bash
# 在 Nginx 容器內測試連接到 PostgreSQL
kubectl exec deployment/nginx-deployment -- sh -c \
  'nc -zv postgres-deployment 5432'

# 或使用完整名稱
kubectl exec deployment/nginx-deployment -- sh -c \
  'nc -zv postgres-deployment.default.svc.cluster.local 5432'
```

---

# 第 5 章：部署有狀態應用 - PostgreSQL

與無狀態應用（如 Nginx）不同，PostgreSQL 是有狀態應用。有狀態應用需要數據持久化和穩定的身份。本章將展示如何部署和管理 PostgreSQL。

## 5.1 理解有狀態應用

### 無狀態 vs 有狀態

| 特性 | 無狀態（Nginx） | 有狀態（PostgreSQL） |
|------|-----------------|----------------------|
| 數據持久化 | 不需要 | 需要（數據必須保存） |
| Pod 身份 | 可互換 | 重要（Pod 1 ≠ Pod 2） |
| 副本 | 可多個相同副本 | 通常 1 個主節點 |
| 更新 | 可同時停止多個 | 必須逐個更新 |
| 存儲 | 無狀態無需 | 需要 PersistentVolume |

### PostgreSQL 的需求

- **數據持久化**：數據必須在 Pod 重啟後保存
- **網路身份**：需要穩定的主機名
- **有序啟動**：Pod 必須按順序啟動
- **故障恢復**：自動重建失敗的 Pod

## 5.2 查看 PostgreSQL 配置

### 在 multi-app-deployment.yaml 中查看 PostgreSQL

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: postgres-deployment
spec:
  replicas: 1
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
      - name: postgres
        image: postgres:latest
        ports:
        - containerPort: 5432
        env:
        - name: POSTGRES_PASSWORD
          value: "password123"
```

### 配置詳解

| 字段 | 說明 |
|------|------|
| `replicas: 1` | 只運行 1 個 PostgreSQL 實例 |
| `image: postgres:latest` | 使用官方 PostgreSQL 鏡像 |
| `containerPort: 5432` | PostgreSQL 的標準端口 |
| `env` | 環境變數 |
| `POSTGRES_PASSWORD` | PostgreSQL 根密碼 |

**注意**：這個配置缺少持久化存儲（PersistentVolume），這在實際應用中是必需的。

## 5.3 部署 PostgreSQL

### 步驟 1：應用 PostgreSQL Deployment

```bash
# 應用多應用 Deployment（包括 PostgreSQL 和 Redis）
kubectl apply -f deployments/multi-app-deployment.yaml

# 預期輸出：
# deployment.apps/postgres-deployment created
# deployment.apps/redis-deployment created
```

### 步驟 2：驗證部署

```bash
# 查看所有 Deployment
kubectl get deployments

# 查看 PostgreSQL Pod
kubectl get pods | grep postgres

# 預期輸出：
# postgres-deployment-[hash]-[random]   1/1     Running   0          10s

# 詳細信息
kubectl describe deployment postgres-deployment
```

### 步驟 3：創建 PostgreSQL Service

```bash
# 為 PostgreSQL 創建 ClusterIP Service
kubectl expose deployment postgres-deployment \
  --type=ClusterIP \
  --port=5432 \
  --target-port=5432 \
  --name=postgres-service

# 驗證
kubectl get svc | grep postgres
```

## 5.4 訪問和測試 PostgreSQL

### 方法 1：Port Forward

```bash
# 建立本地連接到 PostgreSQL
kubectl port-forward svc/postgres-deployment 5432:5432

# 在另一個終端中，使用 psql 連接
# 安裝 psql（如果未安裝）：brew install libpq
psql -h localhost -U postgres -c "SELECT version();"

# 提示輸入密碼：password123
```

### 方法 2：在容器內執行命令

```bash
# 進入 PostgreSQL 容器
kubectl exec -it deployment/postgres-deployment -- /bin/bash

# 在容器內連接到 PostgreSQL
psql -U postgres

# PostgreSQL 命令行：
\l                           # 列出所有數據庫
\du                          # 列出所有用戶
SELECT version();            # 查看版本
\q                           # 退出 psql

# 退出容器
exit
```

### 方法 3：從其他 Pod 連接

```bash
# 從 Nginx 容器測試連接
kubectl exec deployment/nginx-deployment -- nc -zv postgres-deployment 5432

# 預期輸出：
# postgres-deployment 5432 (postgresql) open
```

## 5.5 理解環境變數

### PostgreSQL 的環境變數

PostgreSQL Docker 鏡像支持以下環境變數：

| 變數 | 預設值 | 說明 |
|------|--------|------|
| `POSTGRES_PASSWORD` | 必需 | PostgreSQL 管理員密碼 |
| `POSTGRES_USER` | postgres | PostgreSQL 用戶名 |
| `POSTGRES_DB` | postgres | 創建的初始數據庫名 |

### 存儲安全性警告

⚠️ **注意**：在 YAML 中明文存儲密碼是不安全的。在生產環境中，應使用 Kubernetes Secrets：

```yaml
# 不推薦（明文密碼）
env:
- name: POSTGRES_PASSWORD
  value: "password123"

# 推薦（使用 Secret）
env:
- name: POSTGRES_PASSWORD
  valueFrom:
    secretKeyRef:
      name: postgres-secret
      key: password
```

這將在第 9 章「進階實踐」中詳細介紹。

## 5.6 實踐練習

### 練習 1：查看 PostgreSQL 日誌

```bash
# 查看 PostgreSQL 啟動日誌
kubectl logs deployment/postgres-deployment

# 跟隨日誌
kubectl logs -f deployment/postgres-deployment
```

### 練習 2：在數據庫中創建表和數據

```bash
# 進入 PostgreSQL 容器
kubectl exec -it deployment/postgres-deployment -- psql -U postgres -c \
  "CREATE TABLE users (id SERIAL PRIMARY KEY, name VARCHAR(100));"

# 插入數據
kubectl exec -it deployment/postgres-deployment -- psql -U postgres -c \
  "INSERT INTO users (name) VALUES ('Alice'), ('Bob'), ('Charlie');"

# 查詢數據
kubectl exec -it deployment/postgres-deployment -- psql -U postgres -c \
  "SELECT * FROM users;"
```

### 練習 3：測試故障恢復

```bash
# 查看 PostgreSQL Pod
kubectl get pods | grep postgres

# 刪除 PostgreSQL Pod
kubectl delete pod <postgres-pod-name>

# 立即查看
kubectl get pods | grep postgres

# Deployment 會自動創建新的 Pod
# 檢查新 Pod 的狀態
kubectl describe pod <new-postgres-pod-name>
```

---

# 第 6 章：部署快取層 - Redis

Redis 是一個高效的鍵值存儲系統，常用作快取層和消息隊列。本章將展示如何部署和使用 Redis。

## 6.1 Redis 的角色

### 為什麼使用 Redis？

```
應用程式                    沒有快取：
  │
  ├─ 每次請求都查詢數據庫
  │
  └─ 數據庫響應慢

應用程式                    使用 Redis 快取：
  │
  ├─ 先檢查 Redis
  ├─ 如果數據存在，快速返回
  ├─ 如果不存在，查詢數據庫
  └─ 將結果存儲在 Redis

數據庫
```

### Redis 的特點

- **快速**：所有數據存儲在內存中
- **簡單**：鍵值存儲，易於使用
- **多功能**：支持多種數據結構（字符串、列表、集合等）
- **持久化**：可選的磁盤持久化

## 6.2 查看 Redis 配置

### 在 multi-app-deployment.yaml 中查看 Redis

```yaml
# 這是在同一個文件中，在 PostgreSQL 下方
# (使用 --- 分隔符)

apiVersion: apps/v1
kind: Deployment
metadata:
  name: redis-deployment
spec:
  replicas: 1
  selector:
    matchLabels:
      app: redis
  template:
    metadata:
      labels:
        app: redis
    spec:
      containers:
      - name: redis
        image: redis:latest
        ports:
        - containerPort: 6379
```

### Redis 配置詳解

| 字段 | 說明 |
|------|------|
| `replicas: 1` | 運行 1 個 Redis 實例 |
| `image: redis:latest` | 使用官方 Redis 鏡像 |
| `containerPort: 6379` | Redis 的標準端口 |

## 6.3 部署 Redis

### 檢查 Redis 部署

```bash
# 驗證 Redis 已部署
kubectl get pods | grep redis

# 預期輸出：
# redis-deployment-[hash]-[random]   1/1     Running   0          10m

# 詳細信息
kubectl describe deployment redis-deployment
```

### 為 Redis 創建 Service

```bash
# 如果還沒有 Service，創建一個
kubectl expose deployment redis-deployment \
  --type=ClusterIP \
  --port=6379 \
  --target-port=6379 \
  --name=redis-service

# 驗證
kubectl get svc | grep redis
```

## 6.4 測試和使用 Redis

### 方法 1：Port Forward

```bash
# 建立本地連接到 Redis
kubectl port-forward svc/redis-deployment 6379:6379

# 在另一個終端中，使用 redis-cli 連接
# 安裝 redis-cli（如果未安裝）：brew install redis
redis-cli

# Redis 命令行：
ping                         # 測試連接
set mykey "Hello"            # 設置鍵值
get mykey                    # 獲取值
keys *                       # 列出所有鍵
del mykey                    # 刪除鍵
exit                         # 退出
```

### 方法 2：在容器內執行命令

```bash
# 進入 Redis 容器
kubectl exec -it deployment/redis-deployment -- /bin/sh

# 在容器內連接到 Redis
redis-cli

# Redis 命令行（同上）
ping
set counter 1
incr counter
get counter
exit

# 退出容器
exit
```

### 方法 3：從其他 Pod 連接

```bash
# 在 Nginx 容器內測試連接
kubectl exec deployment/nginx-deployment -- sh -c \
  "echo 'ping' | nc -w 1 redis-deployment 6379"

# 預期輸出：
# +PONG
```

## 6.5 Redis 常用命令

### 基本操作

```bash
# 字符串操作
SET key value              # 設置鍵值
GET key                    # 獲取值
APPEND key " more"         # 追加字符串
STRLEN key                 # 獲取字符串長度
DEL key                    # 刪除鍵

# 計數器
INCR counter               # 增加 1
DECR counter               # 減少 1
INCRBY counter 5           # 增加 5
DECRBY counter 3           # 減少 3
```

### 過期時間

```bash
EXPIRE key 60              # 60 秒後過期
TTL key                    # 查看剩餘時間（秒）
PERSIST key                # 移除過期設置
SETEX key 60 value         # 設置值並設置過期時間
```

### 列表操作

```bash
LPUSH list a b c           # 從左邊推入元素
RPUSH list x y z           # 從右邊推入元素
LPOP list                  # 從左邊彈出
RPOP list                  # 從右邊彈出
LLEN list                  # 列表長度
LRANGE list 0 -1           # 獲取所有元素
```

### 鍵的管理

```bash
KEYS *                     # 列出所有鍵
KEYS user:*                # 列出匹配模式的鍵
EXISTS key                 # 檢查鍵是否存在
TYPE key                   # 查看鍵的類型
DBSIZE                     # 數據庫大小
FLUSHALL                   # 清空所有數據（謹慎！）
```

## 6.6 實踐練習

### 練習 1：使用 Redis 作為應用快取

```bash
# 進入 Redis 容器
kubectl exec -it deployment/redis-deployment -- redis-cli

# 模擬快取用戶數據
SET user:1:name "Alice"
SET user:1:email "alice@example.com"
SET user:2:name "Bob"
SET user:2:email "bob@example.com"

# 檢索數據
GET user:1:name
KEYS user:*

# 設置過期時間（模擬快取過期）
EXPIRE user:1:name 60
TTL user:1:name

exit
```

### 練習 2：查看 Redis 日誌

```bash
# 查看 Redis 啟動日誌
kubectl logs deployment/redis-deployment

# 跟隨實時日誌
kubectl logs -f deployment/redis-deployment
```

### 練習 3：測試容器間通信

```bash
# 在 Nginx 容器中調用 Redis
kubectl exec -it deployment/nginx-deployment -- sh

# 安裝 redis-cli（在容器內）
apt-get update && apt-get install -y redis-tools

# 連接到 Redis
redis-cli -h redis-deployment ping

# 應該返回 PONG
exit
```

---

# 第 7 章：容器偵錯和日誌

當事情出錯時，你需要知道如何調查問題。本章將介紹如何使用日誌和偵錯工具來排查問題。

## 7.1 查看日誌

### 查看 Pod 日誌

```bash
# 查看特定 Pod 的日誌
kubectl logs <pod-name>

# 例如：查看 Nginx 日誌
kubectl logs deployment/nginx-deployment

# 跟隨日誌（實時）
kubectl logs -f deployment/nginx-deployment

# 查看最後 100 行
kubectl logs --tail=100 deployment/nginx-deployment

# 查看最後 10 分鐘的日誌
kubectl logs --since=10m deployment/nginx-deployment
```

### 多容器 Pod 的日誌

```bash
# 查看特定容器的日誌
kubectl logs <pod-name> -c <container-name>

# 查看所有容器的日誌
kubectl logs <pod-name> --all-containers=true
```

### 實踐：分析日誌

```bash
# 查看 PostgreSQL 啟動日誌
kubectl logs deployment/postgres-deployment

# 查看是否有錯誤
kubectl logs deployment/postgres-deployment | grep -i error

# 查看 Redis 日誌
kubectl logs deployment/redis-deployment
```

## 7.2 進入容器（exec）

### 基本 exec 命令

```bash
# 進入容器的 shell
kubectl exec -it <pod-name> -- /bin/sh

# 或使用 bash（如果容器有 bash）
kubectl exec -it <pod-name> -- /bin/bash

# 例如：進入 Nginx 容器
kubectl exec -it deployment/nginx-deployment -- /bin/sh
```

### 執行特定命令

```bash
# 查看進程
kubectl exec <pod-name> -- ps aux

# 查看文件
kubectl exec <pod-name> -- ls -la /

# 查看環境變數
kubectl exec <pod-name> -- env

# 測試網路連接
kubectl exec <pod-name> -- curl http://localhost:80

# 使用 ping 測試連接
kubectl exec <pod-name> -- ping -c 1 google.com
```

## 7.3 檢查資源詳情

### 使用 describe 命令

```bash
# 查看 Pod 的詳細信息（包括事件）
kubectl describe pod <pod-name>

# 查看 Deployment 的詳細信息
kubectl describe deployment nginx-deployment

# 查看 Service 的詳細信息
kubectl describe svc nginx-service
```

### 理解 describe 輸出

```
Name:           nginx-deployment-xxx-yyy
Namespace:      default
Priority:       0
Node:           minikube
Start Time:     Fri, 31 Jan 2025 12:34:56 +0000
Labels:         app=nginx
Annotations:    <none>
Status:         Running
IP:             10.244.0.5
IPs:
  IP:           10.244.0.5
Containers:
  nginx:
    Container ID:   docker://abcd1234...
    Image:          nginx:latest
    Image ID:       docker-pullable://nginx@sha256:...
    Port:           80/TCP
    State:          Running
      Started:      Fri, 31 Jan 2025 12:35:00 +0000
    Ready:          True
    Restart Count:  0
    Environment:    <none>
    Mounts:
      /var/run/secrets/kubernetes.io/serviceaccount from default-token-xxxxx (ro)
Events:
  Type    Reason     Age    From     Message
  ----    ------     ----   ----     -------
  Normal  Scheduled  10m    default-scheduler  Successfully assigned default/nginx-deployment-xxx-yyy to minikube
  Normal  Pulling    10m    kubelet             Pulling image "nginx:latest"
  Normal  Pulled     10m    kubelet             Successfully pulled image "nginx:latest"
  Normal  Created    10m    kubelet             Created container nginx
  Normal  Started    10m    kubelet             Started container nginx
```

## 7.4 獲取資源信息

### YAML 格式查看配置

```bash
# 查看 Pod 的 YAML
kubectl get pod <pod-name> -o yaml

# 查看 Deployment 的 YAML
kubectl get deployment nginx-deployment -o yaml

# 查看 Service 的 YAML
kubectl get svc nginx-service -o yaml
```

### JSON 格式查看配置

```bash
# 查看 Pod 的 JSON
kubectl get pod <pod-name> -o json

# 使用 jq 格式化
kubectl get pod <pod-name> -o json | jq .spec.containers
```

## 7.5 監控和故障排除

### 查看事件

```bash
# 查看最近的事件
kubectl get events --sort-by='.lastTimestamp'

# 查看特定對象的事件
kubectl describe pod <pod-name>    # 事件在輸出底部

# 監控事件（實時）
kubectl get events -w
```

### 常見問題的診斷步驟

#### 問題：Pod 不運行

```bash
# 1. 查看 Pod 狀態
kubectl get pods

# 2. 詳細信息
kubectl describe pod <pod-name>

# 3. 查看日誌
kubectl logs <pod-name>

# 4. 檢查事件
kubectl get events --sort-by='.lastTimestamp'
```

#### 問題：無法連接到服務

```bash
# 1. 檢查 Service 是否存在
kubectl get svc

# 2. 查看 Service 的 Endpoints
kubectl get endpoints <service-name>

# 3. 檢查 Pod 是否運行
kubectl get pods -l <label-selector>

# 4. 從另一個 Pod 測試連接
kubectl exec <test-pod> -- curl <service-name>:80

# 5. 檢查防火牆/網路策略
kubectl get networkpolicies
```

#### 問題：容器持續重啟（CrashLoopBackOff）

```bash
# 1. 查看最近的日誌
kubectl logs <pod-name> --tail=100

# 2. 查看上一次運行的日誌
kubectl logs <pod-name> --previous

# 3. 查看容器退出代碼
kubectl describe pod <pod-name> | grep -A 10 "Last State"

# 4. 檢查鏡像是否存在
kubectl describe pod <pod-name> | grep Image
```

## 7.6 實踐練習

### 練習 1：使用 exec 探索容器

```bash
# 進入 Nginx 容器
kubectl exec -it deployment/nginx-deployment -- /bin/sh

# 在容器內進行探索
cd /etc/nginx           # Nginx 配置目錄
cat nginx.conf          # 查看配置文件

cd /usr/share/nginx/html  # Nginx 默認文件目錄
ls -la                  # 查看文件

# 檢查進程
ps aux

# 檢查監聽的端口
netstat -an | grep LISTEN

exit
```

### 練習 2：故意產生錯誤並偵錯

```bash
# 在 PostgreSQL 容器內終止服務（模擬故障）
kubectl exec deployment/postgres-deployment -- pkill -f postgres

# 立即查看 Pod 狀態
kubectl get pods

# Pod 會進入 CrashLoopBackOff 狀態
# 查看日誌
kubectl logs deployment/postgres-deployment --tail=50

# Deployment 會自動重啟 Pod
# 觀察恢復過程
kubectl get pods -w
```

### 練習 3：網路診斷

```bash
# 查看 Nginx 能否連接到 PostgreSQL
kubectl exec deployment/nginx-deployment -- sh -c \
  'echo "Testing PostgreSQL" && nc -zv postgres-deployment 5432'

# 查看 Nginx 能否連接到 Redis
kubectl exec deployment/nginx-deployment -- sh -c \
  'echo "Testing Redis" && nc -zv redis-deployment 6379'

# 測試 DNS 解析
kubectl exec deployment/nginx-deployment -- nslookup postgres-deployment

# 測試跨 Pod 的 HTTP 連接
kubectl exec deployment/nginx-deployment -- curl -s http://localhost:80 | head -20
```

---

# 第 8 章：實踐 - 完整部署工作流

本章將整合之前學習的所有內容，展示一個完整的部署工作流。我們將從零開始部署所有三個應用，並驗證它們的運作。

## 8.1 預備檢查

### 確保環境就緒

```bash
# 1. 驗證 Minikube 運行中
minikube status

# 預期輸出：
# minikube
# type: Control Plane
# host: Running
# kubelet: Running
# apiserver: Running

# 2. 驗證 kubectl 連接
kubectl cluster-info

# 3. 查看集群資源
kubectl get nodes
kubectl get namespaces
```

## 8.2 部署所有應用

### 步驟 1：應用 Deployments

```bash
# 導航到項目目錄
cd ~/k8s-beginner-guide

# 部署 Nginx
kubectl apply -f deployments/nginx-deployment.yaml

# 部署 PostgreSQL 和 Redis（在同一個文件中）
kubectl apply -f deployments/multi-app-deployment.yaml

# 驗證
kubectl get deployments
kubectl get pods
```

### 步驟 2：創建所有 Services

```bash
# Nginx - NodePort（用於外部訪問）
kubectl expose deployment nginx-deployment \
  --type=NodePort \
  --port=80 \
  --name=nginx-service

# PostgreSQL - ClusterIP（內部訪問）
kubectl expose deployment postgres-deployment \
  --type=ClusterIP \
  --port=5432 \
  --name=postgres-service

# Redis - ClusterIP（內部訪問）
kubectl expose deployment redis-deployment \
  --type=ClusterIP \
  --port=6379 \
  --name=redis-service

# 驗證所有 Services
kubectl get svc
```

## 8.3 驗證完整部署

### 查看所有資源

```bash
# 一個命令查看所有資源
kubectl get all

# 預期輸出應包括：
# - 3 個 Deployments（nginx, postgres, redis）
# - 3 個 Pods（對應每個 Deployment）
# - 3 個 Services（nginx-service, postgres-service, redis-service）
# - 3 個 ReplicaSets（由 Deployments 自動創建）
```

### 詳細驗證

```bash
# 1. 驗證所有 Pods 都在運行
kubectl get pods
# 預期：所有 STATUS 都是 Running

# 2. 驗證 Services 的 Endpoints
kubectl get endpoints

# 3. 查看 NodePort 映射
kubectl get svc nginx-service -o wide
# 查看 PORT(S) 欄位中的端口映射

# 4. 驗證每個應用的狀態
kubectl describe deployment nginx-deployment
kubectl describe deployment postgres-deployment
kubectl describe deployment redis-deployment
```

## 8.4 測試應用交互

### 測試 1：訪問 Nginx

```bash
# 方法 1：透過 Minikube 打開瀏覽器
minikube service nginx-service

# 方法 2：手動訪問
MINIKUBE_IP=$(minikube ip)
curl http://$MINIKUBE_IP:32173

# 預期：Nginx 歡迎頁面 HTML
```

### 測試 2：容器間網路通信

```bash
# 從 Nginx 測試連接到 PostgreSQL
kubectl exec deployment/nginx-deployment -- sh -c \
  'echo "Connecting to PostgreSQL..." && \
   nc -zv postgres-service 5432 && \
   echo "Success!"'

# 從 Nginx 測試連接到 Redis
kubectl exec deployment/nginx-deployment -- sh -c \
  'echo "Connecting to Redis..." && \
   nc -zv redis-service 6379 && \
   echo "Success!"'

# 從 PostgreSQL 測試連接到 Redis
kubectl exec deployment/postgres-deployment -- sh -c \
  'echo "Connecting to Redis..." && \
   nc -zv redis-service 6379 && \
   echo "Success!"'
```

### 測試 3：DNS 解析

```bash
# 驗證 Service DNS 名稱可解析
kubectl exec deployment/nginx-deployment -- nslookup postgres-service

kubectl exec deployment/nginx-deployment -- nslookup redis-service

# 預期：應該看到 Service 的 IP 地址
```

### 測試 4：數據持久化（PostgreSQL）

```bash
# 在 PostgreSQL 中創建數據
kubectl exec deployment/postgres-deployment -- psql -U postgres -c \
  "CREATE TABLE IF NOT EXISTS test_data (id SERIAL PRIMARY KEY, message TEXT);"

kubectl exec deployment/postgres-deployment -- psql -U postgres -c \
  "INSERT INTO test_data (message) VALUES ('Data created on $(date)');"

# 查詢數據
kubectl exec deployment/postgres-deployment -- psql -U postgres -c \
  "SELECT * FROM test_data;"

# 刪除 Pod 並觀察數據是否保存
kubectl delete pod -l app=postgres

# 等待新 Pod 啟動
sleep 10

# 查詢數據（在實際環境中，如果沒有 PersistentVolume，數據將丟失）
kubectl exec deployment/postgres-deployment -- psql -U postgres -c \
  "SELECT * FROM test_data;"
```

### 測試 5：Redis 快取

```bash
# 在 Redis 中存儲數據
kubectl exec deployment/redis-deployment -- redis-cli SET app_version "1.0.0"

# 從另一個 Pod 檢索數據
kubectl exec deployment/nginx-deployment -- sh -c \
  'redis-cli -h redis-service GET app_version'

# 預期：應該看到 "1.0.0"
```

## 8.5 監控應用狀態

### 實時監控

```bash
# 實時監控 Pods 狀態
kubectl get pods -w

# 實時監控 Services
kubectl get svc -w

# 實時監控事件
kubectl get events -w
```

### 健康檢查

```bash
# 查看每個 Pod 的狀態詳情
kubectl describe pod -l app=nginx
kubectl describe pod -l app=postgres
kubectl describe pod -l app=redis

# 查看每個 Deployment 的副本狀態
kubectl get deployment -o wide

# 檢查是否有失敗的 Pods
kubectl get pods --field-selector=status.phase!=Running
```

## 8.6 完整工作流總結

### 部署清單

```bash
# 簡單的部署腳本（可保存為 deploy.sh）
#!/bin/bash

echo "Step 1: Deploying Nginx..."
kubectl apply -f deployments/nginx-deployment.yaml

echo "Step 2: Deploying PostgreSQL and Redis..."
kubectl apply -f deployments/multi-app-deployment.yaml

echo "Step 3: Creating Services..."
kubectl expose deployment nginx-deployment --type=NodePort --port=80 --name=nginx-service
kubectl expose deployment postgres-deployment --type=ClusterIP --port=5432 --name=postgres-service
kubectl expose deployment redis-deployment --type=ClusterIP --port=6379 --name=redis-service

echo "Step 4: Waiting for Pods to start..."
sleep 10

echo "Step 5: Verifying deployment..."
kubectl get all

echo "Step 6: Testing connectivity..."
kubectl exec deployment/nginx-deployment -- nc -zv postgres-service 5432
kubectl exec deployment/nginx-deployment -- nc -zv redis-service 6379

echo "Deployment complete!"
echo "Access Nginx at: http://$(minikube ip):32173"
```

---

# 第 9 章：進階實踐

現在你已經掌握了基礎知識，讓我們探索更高級的 Kubernetes 功能。

## 9.1 使用 Secrets 保護敏感數據

### 問題：明文密碼

當前的配置在 YAML 中使用明文密碼：

```yaml
env:
- name: POSTGRES_PASSWORD
  value: "password123"  # 不安全！
```

### 解決方案：Kubernetes Secrets

#### 創建 Secret

```bash
# 方法 1：從命令行創建
kubectl create secret generic postgres-secret \
  --from-literal=password=secure-password-123

# 驗證
kubectl get secrets
kubectl describe secret postgres-secret

# 方法 2：使用 YAML（不推薦在 Git 中提交）
kubectl apply -f - <<EOF
apiVersion: v1
kind: Secret
metadata:
  name: postgres-secret
type: Opaque
stringData:
  password: secure-password-123
EOF
```

#### 在 Deployment 中使用 Secret

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: postgres-deployment
spec:
  template:
    spec:
      containers:
      - name: postgres
        image: postgres:latest
        env:
        - name: POSTGRES_PASSWORD
          valueFrom:
            secretKeyRef:
              name: postgres-secret
              key: password
```

## 9.2 使用 ConfigMaps 管理配置

### 什麼是 ConfigMap？

ConfigMap 用於存儲非敏感的配置數據。

#### 創建 ConfigMap

```bash
# 從命令行創建
kubectl create configmap app-config \
  --from-literal=app_name=MyApp \
  --from-literal=log_level=INFO \
  --from-literal=app_version=1.0.0

# 驗證
kubectl get configmap
kubectl describe configmap app-config
```

#### 從文件創建 ConfigMap

```bash
# 創建配置文件
cat > app-settings.txt <<EOF
DATABASE_HOST=postgres-service
DATABASE_PORT=5432
REDIS_HOST=redis-service
REDIS_PORT=6379
EOF

# 創建 ConfigMap
kubectl create configmap app-settings --from-file=app-settings.txt

# 在容器中使用
kubectl exec deployment/nginx-deployment -- cat /etc/config/app-settings.txt
```

## 9.3 資源限制和請求

### 為什麼限制資源？

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  template:
    spec:
      containers:
      - name: nginx
        image: nginx:latest
        resources:
          requests:
            memory: "64Mi"      # 保證可用
            cpu: "250m"         # 0.25 核
          limits:
            memory: "128Mi"     # 最多使用
            cpu: "500m"         # 0.5 核
```

### 應用資源限制

```bash
# 檢查當前資源使用
kubectl top nodes

kubectl top pods

# 這需要 Metrics Server（Minikube 應該已有）
```

## 9.4 生命週期掛鉤（Hooks）

### 啟動和停止掛鉤

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-with-hooks
spec:
  template:
    spec:
      containers:
      - name: app
        image: my-app:latest
        lifecycle:
          postStart:
            exec:
              command: ["/bin/sh", "-c", "echo 'Container started'"]
          preStop:
            exec:
              command: ["/bin/sh", "-c", "echo 'Container stopping'"]
```

## 9.5 標籤和選擇器進階用法

### 複雜的選擇器

```bash
# 基於多個標籤選擇
kubectl get pods -l app=nginx,tier=frontend

# 基於標籤存在性
kubectl get pods -l app

# 基於標籤不存在
kubectl get pods -l '!app'

# 基於標籤值集合
kubectl get pods -l 'env in (dev, test)'

# 基於標籤值不在集合中
kubectl get pods -l 'env notin (prod)'
```

### 添加標籤

```bash
# 添加標籤到運行中的 Pod
kubectl label pod <pod-name> tier=frontend

# 更改現有標籤
kubectl label pod <pod-name> env=prod --overwrite

# 查看標籤
kubectl get pods --show-labels
```

## 9.6 實踐練習：完整的安全部署

```bash
# 創建 Secret
kubectl create secret generic db-credentials \
  --from-literal=password=SuperSecret123

# 創建 ConfigMap
kubectl create configmap db-config \
  --from-literal=host=postgres-service \
  --from-literal=port=5432

# 應用帶有資源限制的 Deployment
kubectl apply -f - <<EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: secure-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: secure-app
  template:
    metadata:
      labels:
        app: secure-app
        tier: backend
    spec:
      containers:
      - name: app
        image: nginx:latest
        resources:
          requests:
            memory: "64Mi"
            cpu: "100m"
          limits:
            memory: "256Mi"
            cpu: "500m"
        env:
        - name: DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: db-credentials
              key: password
        - name: DB_HOST
          valueFrom:
            configMapKeyRef:
              name: db-config
              key: host
        - name: DB_PORT
          valueFrom:
            configMapKeyRef:
              name: db-config
              key: port
EOF

# 驗證
kubectl get all -l app=secure-app
kubectl exec -it deployment/secure-app -- env | grep DB_
```

---

# 第 10 章：理解資源消耗

了解應用如何消耗資源是優化和規劃 Kubernetes 環境的關鍵。

## 10.1 Kubernetes 資源類型

### CPU

- **單位**：millicores（m）或 cores
  - `100m` = 0.1 核
  - `1000m` = 1 核
- **用途**：處理計算任務
- **特性**：可壓縮（可以被限制，但不會終止 Pod）

### 內存（Memory）

- **單位**：Mi（兆字節）、Gi（吉字節）等
- **用途**：存儲應用數據
- **特性**：不可壓縮（超過限制時 Pod 會被終止）

## 10.2 查看資源消耗

### 使用 top 命令

```bash
# 查看節點資源消耗
kubectl top nodes

# 預期輸出：
# NAME       CPU(cores)   CPU%   MEMORY(bytes)   MEMORY%
# minikube   150m         3%     512Mi           6%

# 查看 Pod 資源消耗
kubectl top pods

# 預期輸出：
# NAME                            CPU(cores)   MEMORY(bytes)
# nginx-deployment-xxx-yyy        10m          20Mi
# postgres-deployment-xxx-yyy     50m          120Mi
# redis-deployment-xxx-yyy        15m          30Mi
```

### 詳細查看

```bash
# 特定 Deployment 的 Pod 資源消耗
kubectl top pods -l app=nginx

# 按命名空間查看
kubectl top pods -n kube-system

# 以百分比查看
kubectl top pods --sort-by=memory

# 查看所有 Pod（包括系統 Pod）
kubectl top pods --all-namespaces
```

## 10.3 理解 Requests 和 Limits

### Requests（請求）

- **作用**：保證 Pod 能獲得的最少資源
- **用途**：Kubernetes 用這個值來決定將 Pod 調度到哪個節點
- **不足**：如果節點不足，Pod 保持 Pending 狀態

### Limits（限制）

- **作用**：Pod 最多能使用的資源
- **CPU**：如果超過，Pod 被限流（會變慢）
- **內存**：如果超過，Pod 被終止（OOMKilled）

### 例子

```yaml
containers:
- name: nginx
  image: nginx:latest
  resources:
    requests:
      memory: "64Mi"     # 最少需要 64MB 內存
      cpu: "250m"        # 最少需要 0.25 核
    limits:
      memory: "256Mi"    # 最多使用 256MB 內存
      cpu: "500m"        # 最多使用 0.5 核
```

### 資源調度原理

```
Node 1: 2 核, 4GB 內存
├─ Pod A: requests 0.5 核, 1GB
├─ Pod B: requests 0.5 核, 1GB
├─ Pod C: requests 0.5 核, 1GB
└─ Pod D: requests 0.5 核, 1GB
   已滿，無法調度更多

新 Pod 需要 0.1 核, 100MB
→ Kubernetes 看 requests
→ Node 1 沒有可用 requests 資源
→ Pod 保持 Pending 狀態
```

## 10.4 資源配額和命名空間隔離

### 創建命名空間

```bash
# 創建命名空間
kubectl create namespace dev
kubectl create namespace prod

# 在命名空間內部署
kubectl -n dev apply -f deployments/nginx-deployment.yaml

# 查看命名空間中的資源
kubectl -n dev get pods

# 查看所有命名空間的資源
kubectl get pods --all-namespaces
```

### 設置資源配額

```bash
# 為命名空間設置資源配額
kubectl apply -f - <<EOF
apiVersion: v1
kind: ResourceQuota
metadata:
  name: compute-quota
  namespace: dev
spec:
  hard:
    requests.cpu: "2"           # 最多 2 核
    requests.memory: "2Gi"      # 最多 2GB
    limits.cpu: "4"             # 限制最多 4 核
    limits.memory: "4Gi"        # 限制最多 4GB
    pods: "10"                  # 最多 10 個 Pod
EOF

# 查看配額使用
kubectl describe resourcequota compute-quota -n dev
```

## 10.5 實踐：監控和優化

### 監控工作流

```bash
# 1. 應用應有資源請求和限制
kubectl apply -f - <<EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: monitored-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: monitored
  template:
    metadata:
      labels:
        app: monitored
    spec:
      containers:
      - name: app
        image: nginx:latest
        resources:
          requests:
            memory: "64Mi"
            cpu: "100m"
          limits:
            memory: "256Mi"
            cpu: "500m"
EOF

# 2. 監控資源消耗
kubectl top pods -l app=monitored

# 3. 檢查是否有 OOMKilled 的 Pod
kubectl describe pods -l app=monitored | grep -A 5 "Last State"

# 4. 根據實際消耗調整 requests 和 limits
# 如果 Pod 經常被 OOMKilled，增加 memory limit
# 如果 Pod 很少使用完整資源，減少 requests
```

### 優化建議

1. **Requests 應該等於或接近實際平均消耗**
   - 太高：浪費資源
   - 太低：Pod 可能無法運行

2. **Limits 應該設置足夠高以應對峰值**
   - 但不要過度配置
   - 監控實際使用情況

3. **使用自動擴展（HPA）**
   - 基於 CPU 使用率自動增加副本

---

# 第 11 章：下一步學習路線

恭喜！你已經掌握了 Kubernetes 的基礎知識。現在讓我們探索下一步的學習方向。

## 11.1 核心進階主題

### 1. StatefulSets（有狀態集）

**何時使用**：數據庫、消息隊列等需要持久化身份的應用

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: mysql
spec:
  serviceName: "mysql"
  replicas: 1
  selector:
    matchLabels:
      app: mysql
  template:
    metadata:
      labels:
        app: mysql
    spec:
      containers:
      - name: mysql
        image: mysql:latest
        volumeMounts:
        - name: data
          mountPath: /var/lib/mysql
  volumeClaimTemplates:
  - metadata:
      name: data
    spec:
      accessModes: [ "ReadWriteOnce" ]
      resources:
        requests:
          storage: 1Gi
```

**學習重點**：
- 有序的 Pod 名稱（mysql-0, mysql-1, mysql-2）
- 持久化身份
- 有序的啟動和停止

### 2. Ingress（入口）

**何時使用**：管理外部 HTTP/HTTPS 訪問

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-ingress
spec:
  rules:
  - host: "app.example.com"
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: nginx-service
            port:
              number: 80
  - host: "api.example.com"
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: api-service
            port:
              number: 8080
```

**學習重點**：
- 基於主機名的路由
- 基於路徑的路由
- TLS/SSL 支持

### 3. PersistentVolumes（持久存儲）

**何時使用**：需要保存數據超過 Pod 生命週期

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: postgres-pv
spec:
  capacity:
    storage: 10Gi
  accessModes:
    - ReadWriteOnce
  hostPath:
    path: "/data/postgres"

---

apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: postgres-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 10Gi

---

apiVersion: apps/v1
kind: Deployment
metadata:
  name: postgres
spec:
  template:
    spec:
      containers:
      - name: postgres
        volumeMounts:
        - name: postgres-storage
          mountPath: /var/lib/postgresql
      volumes:
      - name: postgres-storage
        persistentVolumeClaim:
          claimName: postgres-pvc
```

**學習重點**：
- PersistentVolume 和 PersistentVolumeClaim
- 存儲類（StorageClass）
- 動態配置

## 11.2 容器編排和部署工具

### Helm（Kubernetes 包管理器）

**概念**：像 npm 或 apt 一樣為 Kubernetes 管理應用

```bash
# 安裝 Helm
brew install helm

# 搜索 Charts
helm search repo nginx

# 安裝應用
helm install my-nginx bitnami/nginx

# 升級應用
helm upgrade my-nginx bitnami/nginx --values values.yaml

# 卸載應用
helm uninstall my-nginx
```

**學習資源**：
- [Helm 官方文檔](https://helm.sh/docs/)
- [Artifact Hub](https://artifacthub.io/) - Helm Charts 倉庫

### Kustomize

**概念**：使用覆蓋層管理 Kubernetes 配置

```bash
# Kustomize 項目結構
k8s-app/
├── kustomization.yaml
├── base/
│   ├── deployment.yaml
│   ├── service.yaml
│   └── kustomization.yaml
└── overlays/
    ├── dev/
    │   ├── kustomization.yaml
    │   └── patch.yaml
    └── prod/
        ├── kustomization.yaml
        └── patch.yaml

# 構建和應用
kubectl kustomize overlays/dev | kubectl apply -f -
```

## 11.3 監控和日誌

### Prometheus（指標收集）

```yaml
# ServiceMonitor 示例
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: app-metrics
spec:
  selector:
    matchLabels:
      app: nginx
  endpoints:
  - port: metrics
    interval: 30s
```

### ELK Stack（日誌聚合）

- **Elasticsearch**：存儲和索引日誌
- **Logstash**：處理和轉換日誌
- **Kibana**：日誌可視化和搜索

### 其他工具

- **Grafana**：指標可視化
- **Jaeger**：分佈式追蹤
- **Datadog/New Relic**：商業監控解決方案

## 11.4 安全和合規

### RBAC（基於角色的訪問控制）

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: app-sa

---

apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "watch", "list"]

---

apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: read-pods
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: pod-reader
subjects:
- kind: ServiceAccount
  name: app-sa
  namespace: default
```

### Network Policies（網路策略）

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-all
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  - Egress
```

### Pod Security Policies

```yaml
apiVersion: policy/v1beta1
kind: PodSecurityPolicy
metadata:
  name: restricted
spec:
  privileged: false
  allowPrivilegeEscalation: false
  requiredDropCapabilities:
  - ALL
```

## 11.5 高可用和災難恢復

### 多副本和自動擴展

```bash
# 手動擴展
kubectl scale deployment nginx-deployment --replicas=5

# 自動擴展（需要 Metrics Server）
kubectl autoscale deployment nginx-deployment --min=2 --max=10 --cpu-percent=80
```

### Pod Disruption Budgets（PDB）

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: nginx-pdb
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: nginx
```

## 11.6 集群管理

### kubeadm（生產集群）

```bash
# 初始化控制平面
kubeadm init --pod-network-cidr=10.244.0.0/16

# 加入節點
kubeadm join <control-plane-host>:<control-plane-port> \
  --token <token> \
  --discovery-token-ca-cert-hash sha256:<hash>
```

### 其他集群選項

- **EKS**（Amazon Elastic Kubernetes Service）
- **GKE**（Google Kubernetes Engine）
- **AKS**（Azure Kubernetes Service）
- **DigitalOcean Kubernetes**
- **K3s**（輕量級 Kubernetes）

## 11.7 學習資源推薦

### 官方資源

- [Kubernetes 官方文檔](https://kubernetes.io/docs/)
- [Kubernetes API 參考](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.28/)
- [Kubernetes 示例](https://github.com/kubernetes/examples)

### 認證考試

- **CKAD**（Certified Kubernetes Application Developer）
  - 集中於應用開發
  - 1.5 小時實操考試

- **CKA**（Certified Kubernetes Administrator）
  - 集中於集群管理
  - 3 小時實操考試

### 推薦課程和書籍

1. **Kubernetes in Action**
   - 深入講解 Kubernetes 概念
   - 包含實踐練習

2. **The Kubernetes Book**
   - 快速入門
   - 實際例子

3. **Kubernetes 官方培訓課程**
   - [LFS258 - Kubernetes for Developers](https://training.linuxfoundation.org/training/kubernetes-for-developers/)
   - [LFS461 - Kubernetes Administration](https://training.linuxfoundation.org/training/kubernetes-administration/)

## 11.8 實踐項目建議

### 項目 1：微服務應用

部署一個多層應用：
- 前端（React/Vue）
- 後端 API（Node.js/Python/Go）
- 數據庫（PostgreSQL）
- 快取層（Redis）
- 消息隊列（RabbitMQ）

### 項目 2：CI/CD 管道

集成 Kubernetes 與：
- **GitLab CI/GitHub Actions**：自動構建和測試
- **ArgoCD**：GitOps 部署
- **Jenkins**：自動化部署

### 項目 3：多集群管理

使用 kubefed 或類似工具管理多個 Kubernetes 集群。

### 項目 4：監控和告警

設置完整的監控棧：
- Prometheus 收集指標
- Grafana 可視化
- AlertManager 告警
- 創建有意義的告警規則

## 11.9 社區和支持

### 加入社區

- **Kubernetes Slack**：官方社區聊天
- **Kubernetes 論壇**：提問和討論
- **Stack Overflow**：標籤 `kubernetes`
- **Reddit**：r/kubernetes

### 會議和活動

- **KubeCon**：年度大型 Kubernetes 會議
- **Meetup**：本地 Kubernetes 用戶組
- **WebinarsCloud Native Computing Foundation**：免費在線講座

## 11.10 總結：你已經學會了什麼

在本教程中，你學會了：

✅ **基礎概念**
- 容器、鏡像、Pods、Deployments、Services

✅ **環境設置**
- 在 M2 Mac 上設置 Minikube

✅ **部署和管理應用**
- Nginx（無狀態）、PostgreSQL（有狀態）、Redis（快取層）

✅ **網路和通信**
- Services、DNS、端口映射

✅ **偵錯和故障排除**
- 日誌、exec、describe、事件

✅ **進階主題**
- Secrets、ConfigMaps、資源限制

✅ **監控和優化**
- 資源消耗、top 命令、配額

---

## 下一步行動計劃

1. **深化當前知識**
   - 重新審視本教程的練習
   - 嘗試修改 YAML 配置進行實驗
   - 部署自己的應用

2. **探索進階主題**
   - 學習 StatefulSets 和 Ingress
   - 嘗試 Helm
   - 設置監控

3. **參與社區**
   - 加入 Kubernetes 社區
   - 貢獻到開源項目
   - 分享你的學習經驗

4. **準備認證**
   - 考慮參加 CKAD 或 CKA 考試
   - 這將驗證你的知識並增進技能

---

**祝賀你完成了 Kubernetes 初學者指南！**

現在你已經準備好在生產環境中使用 Kubernetes，或進一步深化你的知識。記住，學習 Kubernetes 是一個持續的過程 — 始終探索、實驗和學習新的最佳實踐。

**開心編程！🚀**
