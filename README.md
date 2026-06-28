# ☁️ AWS Serverless Portfolio — Cloud Resume Challenge

![AWS](https://img.shields.io/badge/AWS-Cloud-orange?style=for-the-badge&logo=amazon-aws)
![Serverless](https://img.shields.io/badge/Architecture-Serverless-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Live-brightgreen?style=for-the-badge)
![Cert](https://img.shields.io/badge/AWS-Cloud%20Practitioner-yellow?style=for-the-badge)

> A fully serverless web application built on AWS with a **real-time visitor counter** — based on the [Cloud Resume Challenge](https://cloudresumechallenge.dev/). This project covers core AWS services tested in the **CLF-C02 (Cloud Practitioner)** exam.

---

## 🌐 Live Demo

🔗 **[https://d3hz90245wbca9.cloudfront.net](https://d3hz90245wbca9.cloudfront.net)**

---

## 🏗️ Architecture

```
User Browser
    │
    ▼  HTTPS
CloudFront (CDN + SSL)
    │
    ▼  Serves HTML
Amazon S3 (Static Website)
    │
    ▼  JavaScript fetch()
API Gateway (HTTP API)
    │
    ▼  Triggers
Lambda Function (Python 3.12)
    │
    ▼  Read & Increment
DynamoDB (visitor-counter table)
    │
    ▼  Returns JSON
{ "count": 5 }  ──▶  Displayed on page
```

---

## 🛠️ AWS Services Used

| Service | Purpose |
|---|---|
| **Amazon S3** | Hosts the static HTML website |
| **CloudFront** | CDN — global delivery + HTTPS |
| **DynamoDB** | NoSQL DB — stores visitor count |
| **Lambda** | Serverless function — increments count |
| **API Gateway** | Exposes Lambda as HTTP endpoint |
| **IAM** | Permissions & roles for Lambda |
| **CloudWatch** | Auto-monitors Lambda logs |

---

## 📁 Project Structure

```
aws-cloud-project/
│
├── index.html              # Main website file (Barcode Scanner app)
├── lambda_function.py      # AWS Lambda backend code
└── README.md               # This file
```

---

## 🚀 Step-by-Step Setup Guide

### ✅ Prerequisites
- AWS Account (Free Tier works)
- Your `index.html` file ready

---

### 📦 Step 1 — Amazon S3 (Static Website Hosting)

**What is S3?**
Amazon S3 (Simple Storage Service) stores files like HTML, CSS, images. We use it to host our website publicly.

**Steps:**
1. Go to **AWS Console → S3 → Create Bucket**
2. Bucket name: `your-name-portfolio` *(must be globally unique)*
3. Region: `ap-south-1` (Mumbai) or closest to you
4. **Uncheck** "Block all public access" ✅
5. Go to **Properties → Static website hosting → Enable**
6. Index document: `index.html`
7. Go to **Permissions → Bucket Policy** → paste this:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::YOUR-BUCKET-NAME/*"
    }
  ]
}
```

8. Upload your `index.html` file

**Result URL:**
```
http://your-bucket.s3-website.ap-south-1.amazonaws.com
```

![S3 Bucket Created](screenshots/s3-bucket.png)

---

### 🌍 Step 2 — Amazon CloudFront (CDN + HTTPS)

**What is CloudFront?**
CloudFront is AWS's CDN. It delivers your website from the nearest server to the user worldwide and adds free HTTPS.

**Steps:**
1. Go to **AWS Console → CloudFront → Create Distribution**
2. Distribution name: `your-portfolio`
3. Distribution type: **Single website or app**
4. Click **Add integration** → Select **Lambda** (skip for now, just set name)
5. On **Enable security** page → Select **"Do not enable security protections"** *(saves cost)*
6. Create distribution
7. Wait **5–10 minutes** for deployment

**Result URL:**
```
https://xxxxxxx.cloudfront.net
```

![CloudFront Created](screenshots/cloudfront-created.png)
![OAC Setup](screenshots/cloudfront-oac.png)

---

### 🗄️ Step 3 — Amazon DynamoDB (Visitor Counter Database)

**What is DynamoDB?**
DynamoDB is a fully managed NoSQL serverless database. It auto-scales and you pay only for what you use.

**Steps:**
1. Go to **AWS Console → DynamoDB → Create table**
2. Table name: `visitor-counter`
3. Partition key: `id` (String)
4. Settings: Default
5. Click **Create table**
6. Open table → **Explore table items → Create item**

| Attribute | Type | Value |
|---|---|---|
| `id` | String | `visitors` |
| `count` | Number | `0` |

7. Click **Create item**

![DynamoDB Table](screenshots/dynamodb-table.png)

---

### ⚡ Step 4 — AWS Lambda (Backend Function)

**What is Lambda?**
Lambda is serverless compute. You write code, AWS runs it when triggered. No servers to manage. Pay per execution.

**Steps:**
1. Go to **AWS Console → Lambda → Create function**
2. Function name: `visitor-counter-function`
3. Runtime: **Python 3.12**
4. Architecture: x86_64
5. Click **Create function**
6. In the code editor, **replace all code** with:

```python
import json
import boto3

dynamodb = boto3.resource('dynamodb')
table = dynamodb.Table('visitor-counter')

def lambda_handler(event, context):
    response = table.update_item(
        Key={'id': 'visitors'},
        UpdateExpression='ADD #count :inc',
        ExpressionAttributeNames={'#count': 'count'},
        ExpressionAttributeValues={':inc': 1},
        ReturnValues='UPDATED_NEW'
    )
    
    count = int(response['Attributes']['count'])
    
    return {
        'statusCode': 200,
        'headers': {
            'Access-Control-Allow-Origin': '*',
            'Content-Type': 'application/json'
        },
        'body': json.dumps({'count': count})
    }
```

7. Click **Deploy**

![Lambda Created](screenshots/lambda-created.png)

---

### 🔐 IAM — Give Lambda Permission to DynamoDB

**Steps:**
1. In Lambda → Click **Configuration tab → Permissions**
2. Click the **Role name** link (opens IAM)
3. Click **Add permissions → Attach policies**
4. Search: `AmazonDynamoDBFullAccess`
5. Check it → Click **Add permissions**

![IAM Policy](screenshots/iam-policy.png)

---

### 🌐 Step 5 — API Gateway (HTTP Endpoint)

**What is API Gateway?**
API Gateway creates a public HTTPS URL for your Lambda function so the browser can call it.

**Steps:**
1. Go to **AWS Console → API Gateway → Create API**
2. Select **HTTP API → Build**
3. API name: `visitor-counter-api`
4. Add integration: **Lambda → visitor-counter-function**
5. Click **Next → Next → Create**
6. Go to **Routes → Create**
   - Method: `GET`
   - Path: `/count`
7. Go to **Integrations → Attach integration** → Select Lambda function
8. Go to **Stages → $default** → Copy **Invoke URL**

Test in browser:
```
https://YOUR-API-ID.execute-api.REGION.amazonaws.com/count
```

Expected response:
```json
{"count": 1}
```

![API Gateway Config](screenshots/api-gateway-config.png)
![API Integration](screenshots/api-integration.png)
![API Stage URL](screenshots/api-stage.png)
![API Working](screenshots/api-working.png)

---

### 💻 Step 6 — Update HTML (Show Visitor Counter)

Add this code just before `</body>` in your `index.html`:

```html
<p>👁️ Total Visitors: <span id="visitorCount">Loading...</span></p>

<script>
  fetch("https://YOUR-API-ID.execute-api.REGION.amazonaws.com/count")
    .then(res => res.json())
    .then(data => {
      document.getElementById("visitorCount").innerText = data.count;
    })
    .catch(() => {
      document.getElementById("visitorCount").innerText = "N/A";
    });
</script>
```

Then:
1. Save the updated `index.html`
2. Go to **S3 → Upload** the new file (overwrite old `index.html`)
3. Go to **CloudFront → Invalidations → Create**
   - Path: `/*`
   - Click Create
4. Wait 1–2 minutes → Open your CloudFront URL

---

## ✅ Final Result

Your website now shows:

```
👁️ Total Visitors: 5
```

Every page visit automatically increments the counter! 🎉

---

## 🔁 How It All Works Together

```
1. User visits CloudFront URL
2. CloudFront serves index.html from S3
3. Browser loads page → JavaScript runs fetch()
4. fetch() calls API Gateway endpoint
5. API Gateway triggers Lambda function
6. Lambda does: DynamoDB count + 1
7. Returns new count as JSON
8. JavaScript shows count on the page
```

---

## 💡 Key Concepts Learned

| Concept | Explanation |
|---|---|
| **Serverless** | No servers to manage — AWS handles infrastructure |
| **CDN** | Serves website from nearest location to user |
| **NoSQL** | Flexible key-value database — no fixed schema |
| **REST API** | Standard way for browser to talk to backend |
| **IAM Role** | Permission system — what each service can do |
| **CORS** | Allows browser to call APIs on different domains |
| **Atomic Operation** | DynamoDB ADD is safe for concurrent updates |

---

## 💰 Cost Estimate

| Service | Free Tier | Estimated Cost |
|---|---|---|
| S3 | 5GB free | ~$0.00 |
| CloudFront | 1TB/month free | ~$0.00 |
| DynamoDB | 25GB + 200M requests free | ~$0.00 |
| Lambda | 1M requests/month free | ~$0.00 |
| API Gateway | 1M calls/month free | ~$0.00 |
| **Total** | | **~$0/month** |

---

## 📄 Resume Description

> *"Built a serverless web application on AWS using S3 for static hosting, CloudFront for global CDN delivery with HTTPS, Lambda and DynamoDB for a real-time visitor counter backend, and API Gateway to expose RESTful endpoints. Implemented IAM roles following least-privilege security principles."*

---

## 📚 References

- [Cloud Resume Challenge](https://cloudresumechallenge.dev/)
- [AWS Lambda Docs](https://docs.aws.amazon.com/lambda/)
- [Amazon DynamoDB Docs](https://docs.aws.amazon.com/dynamodb/)
- [API Gateway Docs](https://docs.aws.amazon.com/apigateway/)
- [AWS Free Tier](https://aws.amazon.com/free/)

---

## 👤 Author

**Srinu**
- AWS Cloud Practitioner (CLF-C02) Candidate
- Project completed: June 28, 2026

---

> ⭐ If this helped you, give it a star!
