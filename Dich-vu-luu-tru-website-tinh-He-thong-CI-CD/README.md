# 🚀 Portfolio CI/CD Framework

Trang web portfolio tĩnh với hệ thống triển khai tự động lên AWS S3 + CloudFront, sử dụng GitHub Actions.

---

## 📁 Cấu trúc dự án

```
portfolio-cicd-framework/
├── index.html                        # Trang portfolio chính
├── assets/
│   ├── css/style.css                 # Stylesheet
│   ├── js/main.js                    # JavaScript
│   └── cv.pdf                        # CV (thêm vào)
├── .github/
│   └── workflows/
│       ├── deploy.yml                # 🚀 Pipeline triển khai tự động
│       └── rollback.yml              # ⏪ Workflow rollback
├── infra/
│   ├── s3-bucket-policy.json         # Policy cho S3 bucket
│   ├── github-actions-iam-policy.json# IAM policy cho GitHub Actions
│   └── cloudfront-config.json        # Cấu hình tham khảo CloudFront
├── .htmlhintrc                       # Cấu hình kiểm tra HTML
└── README.md
```

---

## ⚙️ Thiết lập từ đầu

### Bước 1 — Tạo S3 Bucket

```bash
# Tạo bucket (tên bucket = tên miền nếu dùng Route 53)
aws s3 mb s3://your-portfolio-bucket --region ap-southeast-1

# Tắt Block Public Access (CloudFront sẽ đọc qua OAC)
aws s3api put-public-access-block \
  --bucket your-portfolio-bucket \
  --public-access-block-configuration \
    "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true"

# Bật Static website hosting (cần cho SPA routing)
aws s3 website s3://your-portfolio-bucket \
  --index-document index.html \
  --error-document index.html
```

### Bước 2 — Tạo CloudFront Distribution

1. Vào **AWS Console → CloudFront → Create Distribution**
2. Origin: chọn S3 bucket của bạn
3. **Origin Access Control (OAC)**: tạo mới, CloudFront sẽ tự thêm policy vào S3
4. Viewer Protocol Policy: **Redirect HTTP to HTTPS**
5. Alternate domain names: `yourdomain.com`, `www.yourdomain.com`
6. SSL Certificate: chọn từ **ACM** (phải tạo cert ở `us-east-1`)
7. Default root object: `index.html`
8. Thêm Custom Error Response: 403/404 → 200 → `/index.html`

> 📋 Tham khảo `infra/cloudfront-config.json` để xem chi tiết cấu hình

### Bước 3 — Cấu hình Route 53 & HTTPS

```bash
# Tạo Hosted Zone (nếu chưa có)
aws route53 create-hosted-zone \
  --name yourdomain.com \
  --caller-reference $(date +%s)

# Thêm A record trỏ về CloudFront (thay bằng domain name của distribution)
# Loại: A / Alias → CloudFront distribution
```

**Cấu hình SSL:**
- Vào **ACM (us-east-1)** → Request a public certificate
- Xác thực qua DNS (thêm CNAME record vào Route 53)
- Sau khi cấp → gắn vào CloudFront Distribution

### Bước 4 — Cấu hình IAM cho GitHub Actions (OIDC)

> ✅ OIDC an toàn hơn: không cần lưu AWS Access Key trong Secrets

```bash
# 1. Thêm GitHub OIDC provider vào AWS IAM
aws iam create-open-id-connect-provider \
  --url https://token.actions.githubusercontent.com \
  --client-id-list sts.amazonaws.com \
  --thumbprint-list 6938fd4d98bab03faadb97b34396831e3780aea1

# 2. Tạo IAM Role với Trust Policy cho GitHub Actions
# Trust Policy (thay YOUR-GITHUB-USERNAME và YOUR-REPO-NAME):
cat > trust-policy.json << 'EOF'
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {
      "Federated": "arn:aws:iam::YOUR-ACCOUNT-ID:oidc-provider/token.actions.githubusercontent.com"
    },
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": {
      "StringEquals": {
        "token.actions.githubusercontent.com:aud": "sts.amazonaws.com"
      },
      "StringLike": {
        "token.actions.githubusercontent.com:sub": "repo:YOUR-GITHUB-USERNAME/YOUR-REPO-NAME:*"
      }
    }
  }]
}
EOF

aws iam create-role \
  --role-name GitHubActions-Portfolio-Deploy \
  --assume-role-policy-document file://trust-policy.json

# 3. Đính kèm Permission Policy (từ infra/github-actions-iam-policy.json)
# Nhớ thay YOUR-BUCKET-NAME, YOUR-ACCOUNT-ID, YOUR-DISTRIBUTION-ID
aws iam put-role-policy \
  --role-name GitHubActions-Portfolio-Deploy \
  --policy-name PortfolioDeployPolicy \
  --policy-document file://infra/github-actions-iam-policy.json
```

### Bước 5 — Cấu hình GitHub Repository

Vào **Settings → Secrets and variables → Actions**:

| Loại | Tên | Giá trị |
|------|-----|---------|
| **Secret** | `AWS_IAM_ROLE_ARN` | `arn:aws:iam::123456789:role/GitHubActions-Portfolio-Deploy` |
| **Variable** | `S3_BUCKET_NAME` | `your-portfolio-bucket` |
| **Variable** | `CLOUDFRONT_DISTRIBUTION_ID` | `EXXXXXXXXXX` |
| **Variable** | `AWS_REGION` | `ap-southeast-1` |
| **Variable** | `CUSTOM_DOMAIN` | `yourdomain.com` |

---

## 🔄 Quy trình CI/CD

```
Developer pushes code
        │
        ▼
   GitHub Actions
        │
   ┌────▼────┐     ┌──────────────┐     ┌───────────────┐
   │Validate │────▶│  Upload S3   │────▶│  Invalidate   │
   │HTML/CSS │     │  (sync)      │     │  CloudFront   │
   └─────────┘     └──────────────┘     └───────┬───────┘
                                                │
                                        ┌───────▼───────┐
                                        │  Smoke Test   │
                                        │ (HTTP check)  │
                                        └───────────────┘
```

**Thời gian triển khai:** ~60–90 giây từ khi push đến khi live.

---

## ⏪ Rollback

Khi cần hoàn tác về commit trước đó:

1. Vào **GitHub → Actions → "⏪ Rollback Deploy"**
2. Click **"Run workflow"**
3. Nhập SHA của commit muốn rollback (ví dụ: `a1b2c3d`)
4. Nhập lý do → **Run workflow**

```bash
# Tìm SHA của commit muốn rollback
git log --oneline -10
```

---

## 🔍 Cache Strategy

| Loại file | Cache-Control | Lý do |
|-----------|---------------|-------|
| `*.html` | `no-cache` | Luôn lấy bản mới nhất |
| `*.css`, `*.js` | `max-age=31536000, immutable` | Cache 1 năm (dùng hash trong tên file) |
| `*.png`, `*.jpg` | `max-age=31536000, immutable` | Cache 1 năm |

---

## 💰 Chi phí ước tính (AWS, ~10k lượt xem/tháng)

| Dịch vụ | Chi phí |
|---------|---------|
| S3 Storage (< 1GB) | ~$0.02/tháng |
| CloudFront (10GB transfer) | ~$0.85/tháng |
| Route 53 (1 hosted zone) | $0.50/tháng |
| ACM SSL Certificate | Miễn phí |
| **Tổng** | **~$1.37/tháng** |

---

## 🛠️ Thay thế miễn phí (Alternatives)

| Dịch vụ | S3 + CloudFront | Cloudflare Pages | Netlify |
|---------|----------------|-----------------|---------|
| CI/CD | GitHub Actions | Tích hợp sẵn | Tích hợp sẵn |
| CDN | CloudFront | Cloudflare | Netlify CDN |
| HTTPS | ACM (miễn phí) | Miễn phí | Miễn phí |
| Custom domain | Route 53 ($0.5) | Miễn phí | Miễn phí |
| Giá | ~$1-2/tháng | **Miễn phí** | Miễn phí (giới hạn) |

> 💡 **Dùng AWS S3 + CloudFront** để học và demo kỹ năng cloud. Dùng **Cloudflare Pages** nếu muốn miễn phí hoàn toàn.
