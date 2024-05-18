### Backend Deployment

1. **Archive Backend:**
   - Navigate to the backend directory.
   - Run the following command to zip the backend, excluding the node_modules and .env files:
     ```sh
     zip -r footie-backend.zip . -x "node_modules/*" -x ".env"
     ```

2. **Upload to Elastic Beanstalk:**
   - Log in to the AWS Elastic Beanstalk console.
   - Use the "Upload and deploy new version" option to upload `footie-backend.zip`.

### Frontend Deployment

1. **Build Frontend:**
   - Navigate to the frontend directory.
   - Run the build command:
     ```sh
     npm run build
     ```

2. **Upload to S3:**
   - Go to your S3 bucket.
   - Delete all existing frontend files.
   - Upload the contents of the `build` folder to the S3 bucket.

3. **Invalidate CloudFront Cache:**
   - Navigate to the CloudFront distribution in the AWS console.
   - Invalidate the cache to ensure the new files are served.
