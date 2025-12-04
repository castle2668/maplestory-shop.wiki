## 1. 登入 AWS Console

前往 https://console.aws.amazon.com/
登入你的帳號

## 2. 建立 EC2 實例

在搜尋欄輸入「EC2」
點擊「EC2」
點擊「Launch Instance」

## 3. 設定實例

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

## 4. 等待實例啟動

點擊「View all instances」
等待狀態變為「Running」（約 1-2 分鐘）
記下「Public IPv4 address」（例如：54.123.45.67）
