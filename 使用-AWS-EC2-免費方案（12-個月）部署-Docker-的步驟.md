# 完整部署步驟

## 步驟 1：建立 EC2 實例

### 1.1 登入 AWS Console

1. 前往 https://console.aws.amazon.com/
2. 登入你的帳號

### 1.2 建立 EC2 實例

1. 在搜尋欄輸入「EC2」
2. 點擊「EC2」
3. 點擊「Launch Instance」

### 1.3 設定實例

```text
Name: maplestory-shop

Application and OS Images (AMI):
→ 選擇「Amazon Linux 2023 AMI」（免費）

Instance type:
→ 選擇「t2.micro」（免費，Free tier eligible）

Key pair (login):
→ 點擊「Create new key pair」
→ Name: maplestory-shop-key
→ Key pair type: RSA
→ Private key file format: .pem
→ 點擊「Create key pair」
→ ⚠️ 重要：下載 .pem 檔案並妥善保存！

Network settings:
→ 點擊「Edit」
→ Security group name: maplestory-shop-sg
→ 新增規則：
  - Type: SSH, Port: 22, Source: My IP
  - Type: HTTP, Port: 80, Source: Anywhere-IPv4
  - Type: Custom TCP, Port: 3000, Source: Anywhere-IPv4
→ 點擊「Launch instance」
```

### 1.4 等待實例啟動

* 點擊「View all instances」
* 等待狀態變為「Running」（約 1-2 分鐘）
* 記下「Public IPv4 address」（例如：54.123.45.67）

## 步驟 2：連接到 EC2 實例

### 2.1 設定 Key 檔案權限（Mac/Linux）

```bash
# 在本地終端機執行
cd ~/Downloads  # 或你下載 .pem 檔案的位置

# 設定權限（重要！）
chmod 400 maplestory-shop-key.pem

# 連接到 EC2 實例
ssh -i maplestory-shop-key.pem ec2-user@你的Public-IP
# 例如：ssh -i maplestory-shop-key.pem ec2-user@54.123.45.67
```

## 步驟 3：安裝 Docker

在 EC2 實例上執行：

```bash
# 更新系統
sudo yum update -y

# 安裝 Docker
sudo yum install docker -y

# 啟動 Docker 服務
sudo systemctl start docker
sudo systemctl enable docker

# 將 ec2-user 加入 docker 群組（這樣不需要 sudo）
sudo usermod -aG docker ec2-user

# 驗證 Docker 安裝
docker --version
# 應該顯示：Docker version 24.x.x 或類似

# 重新載入群組權限（或登出再登入）
newgrp docker

# 測試 Docker（不需要 sudo）
docker run hello-world
```

## 步驟 4：安裝 Docker Compose

```bash
# 下載 Docker Compose
sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose

# 設定執行權限
sudo chmod +x /usr/local/bin/docker-compose

# 驗證安裝
docker-compose --version
# 應該顯示：Docker Compose version v2.x.x
```

## 步驟 5：上傳你的專案

使用 Git（推薦）

```bash
# 安裝 Git
sudo yum install git -y

# Clone 你的專案
git clone https://github.com/你的用戶名/maplestory-shop.git
# 或使用你的 Git 倉庫 URL

cd maplestory-shop
```

## 步驟 6：設定環境變數

```bash
# 建立 .env 檔案
nano .env

# 貼上你的環境變數（從本地的 .env 複製）
# 按 Ctrl+X，然後 Y，然後 Enter 儲存
```

## 步驟 7：啟動應用程式

```bash
# 建置並啟動容器
docker-compose up -d --build

# 查看日誌
docker-compose logs -f

# 如果一切正常，按 Ctrl+C 退出日誌查看
```

## 步驟 8：訪問你的網站

在瀏覽器訪問：

```text
http://你的Public-IP:3000
```

例如：

```text
http://54.123.45.67:3000
```