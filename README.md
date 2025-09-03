# Task 3 – Multi-Cloud Architecture (AWS + GCP)

## 📌 Objective
Design and demonstrate a **multi-cloud architecture** by integrating services from two providers.

## 🚀 Steps Followed
### Part A: AWS (Storage)
1. Created an **S3 bucket** in AWS.
2. Uploaded a sample file (`hello.txt`) to the bucket.
3. Generated a **pre-signed URL** for file access.

### Part B: GCP (Compute)
1. Created a **VM instance** in Google Cloud Platform.
2. Installed **AWS CLI** on the VM:
   ```bash
   sudo apt update
   sudo apt install awscli -y
   ```
3. Configured AWS CLI with Access Key + Secret Key.
4. Tested multi-cloud setup:
   ```bash
   aws s3 ls
   aws s3 cp s3://your-bucket-name/hello.txt .
   cat hello.txt
   ```

## 📷 Screenshots
- AWS S3 File Upload → ![S3](./screenshots/s3.png)  
- GCP VM fetching S3 file → ![GCP VM](./screenshots/gcp-vm.png)  
- Architecture Diagram → ![Diagram](./architecture-diagram.png)

## ✅ Outcome
- Successfully integrated AWS S3 with GCP VM.
- Demonstrated **interoperability** between cloud providers.
