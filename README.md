# Smart Image Analyzer – Durable Functions
CST8917 – Serverless Applications   

## Overview
This project implements a Smart Image Analyzer using Azure Durable Functions.

When an image is uploaded to Blob Storage:
- 4 analysis activities run in parallel (Fan-Out/Fan-In)
- A report is generated
- Results are stored in Azure Table Storage
- An HTTP endpoint retrieves stored results

---

## How to Run Locally

### 1. Install Dependencies
```bash
python -m venv .venv
.venv\Scripts\activate   # Windows
# source .venv/bin/activate  # Mac/Linux
pip install -r requirements.txt
```

### 2. Start Azurite
Start Azurite from VS Code:
```
Azurite: Start
```

### 3. Create Blob Container
Create a container named:
```
images
```

### 4. Run Function App
```bash
func start
```

### 5. Upload Image
Upload a `.jpg` or `.png` file to the `images` container.

### 6. Get Results
Get all results:
```
http://localhost:7071/api/results
```

Get specific result:
```
http://localhost:7071/api/results/{id}
```

---

## Azure Deployment
1. Create Function App (Python 3.12 – Linux – Consumption)
2. Create Storage Account
3. Add Application Setting:
```
ImageStorageConnection = <Storage Connection String>
```
4. Create container:
```
images
```
5. Deploy from VS Code

Test:
```
https://your-function-app.azurewebsites.net/api/results
```

---

## Demo Video
YouTube Link:  
https://youtu.be/FVAJmV-oBsA
---

## Files Included
- function_app.py  
- requirements.txt  
- local.settings.example.json  
- README.md  
