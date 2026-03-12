# Todo App - Phase IV: Docker, Kubernetes & Helm Deployment

This project is a full-stack Todo application with an AI Chatbot, built with a FastAPI backend and a Next.js frontend. It is designed for modern cloud-native deployment using Docker, Kubernetes, and Helm.

## 🚀 Key Features
- **Frontend**: Next.js (React 19) with Tailwind CSS.
- **Backend**: FastAPI (Python 3.11) with SQLModel and PostgreSQL.
- **AI Integration**: Chatbot powered by OpenAI API.
- **Orchestration**: Kubernetes (Minikube) and Helm.

---

## 🛠️ Local Development & Deployment

### 1. Build Docker Images
Build the backend and frontend images separately:
```bash
# Build Frontend
docker build -t todo-frontend:latest ./frontend

# Build Backend
docker build -t todo-backend:latest ./backend
```

### 2. Prepare Minikube
Ensure Minikube is running and load the images:
```bash
minikube start --driver=docker
minikube image load todo-frontend:latest
minikube image load todo-backend:latest
```

### 3. Deploy with Helm
We use a custom Helm chart in the `todo-chatbot` directory. To keep secrets safe, they are stored in a git-ignored `local-values.yaml`.

#### Step A: Configure Secrets
Create a file named `local-values.yaml` in the root (this file is ignored by Git):
```yaml
backend:
  env:
    DATABASE_URL: "your_postgresql_url"
    OPENAI_API_KEY: "your_openai_key"
    BETTER_AUTH_SECRET: "your_secret"
    JWT_SECRET: "your_jwt_secret"
```

#### Step B: Install the Chart
```bash
helm upgrade --install todo-chatbot ./todo-chatbot -f local-values.yaml
```

### 4. Access the App
The frontend is exposed via a NodePort (30007). Use the Minikube tunnel to access it:
```bash
minikube service todo-chatbot-frontend
```

---

## 🔒 Security & Git Workflow
To prevent exposing secrets (like OpenAI API keys) to GitHub:
1. **Never** hardcode secrets in `values.yaml`. Use placeholders and override them with `local-values.yaml`.
2. **Commit Amendment**: if you accidentally committed a secret, use `git commit --amend` after cleaning the file to overwrite the history before pushing.
3. **Push Protection**: GitHub push protection is active to block commits containing sensitive keys.

---

## 📂 Project Structure
- `/frontend`: Next.js application.
- `/backend`: FastAPI application.
- `/todo-chatbot`: Helm chart templates (Deployments, Services, Secrets, ConfigMaps).
- `docker-compose.yml`: (Optional) For quick Docker-only local testing.
