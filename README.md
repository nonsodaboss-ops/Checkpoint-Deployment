# Checkpoint-Deployment
This project is a MERN (MongoDB, Express, React, Node.js) application prepared for deployment as part of the GoMyCode checkpoint.

## 🚀 Project Structure
- **client/** → React frontend
- **server.js** → Express backend entry point
- **public/** → Production build of React app
- **package.json** → Dependencies and scripts
- **.env** → Environment variables (not committed to GitHub)

## ⚙️ Setup Instructions

### 1. Clone the Repository
```bash
git clone https://github.com/nonsodaboss-ops/Checkpoint-Deployment.git
cd Checkpoint-Deployment
2. Install Dependencies
bash
npm install
cd client && npm install
3. Environment Variables
Create a .env file in the root directory:

Code
MONGO_URI=mongodb+srv://<username>:<password>@cluster0.xxxxx.mongodb.net/myDatabase?retryWrites=true&w=majority
PORT=5000
⚠️ Replace <username>, <password>, and cluster0.xxxxx.mongodb.net with your actual MongoDB Atlas credentials.

4. Build Frontend
bash
cd client
npm run build
Copy the build folder into the backend public/ directory.

5. Run Locally
bash
node server.js
Visit http://localhost:5000 (localhost in Bing) to confirm the app runs.

🌐 Deployment on Azure
Create a Web App resource in Azure Portal.

Connect your GitHub repository in Deployment Center.

Configure environment variables in Settings → Configuration:

MONGO_URI

PORT

Deploy and test using the Azure-provided URL.
