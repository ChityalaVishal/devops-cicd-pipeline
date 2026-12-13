# DevOps CI/CD Pipeline

A small Flask app that is tested, containerised, security scanned and deployed automatically.

**Flow:** push to GitHub → pytest → Docker build → Trivy scan → push to GHCR → deploy to AWS EC2 → health check

**Tools:** Python, Flask, Docker, GitHub Actions, Trivy, GitHub Container Registry, AWS EC2

## Run locally
    docker build -t cicd-app .
    docker run -p 5000:5000 cicd-app
Open http://localhost:5000

## Enable deployment
1. Launch an Ubuntu EC2 instance. Allow ports 22 and 80.
2. On it run: `sudo apt update && sudo apt install -y docker.io && sudo usermod -aG docker ubuntu`
3. In the repo, go to Settings → Secrets and variables → Actions.
   Add secrets `EC2_HOST` (public IP) and `EC2_SSH_KEY` (contents of the .pem file).
   Add variable `DEPLOY_ENABLED` = `true`.
4. Push a commit.

Note: GitHub runners need to reach port 22, so this demo opens SSH publicly with key-only login. Stop the instance after testing.


<img width="1911" height="962" alt="image" src="https://github.com/user-attachments/assets/ddf0a70d-5915-42ba-b18d-f2a61c037468" />














<img width="1592" height="843" alt="Screenshot 2026-12-13 160245" src="https://github.com/user-attachments/assets/9ace3ac3-48fe-45ad-a50f-3ad29c9de05a" />
