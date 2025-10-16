GitOps with ArgoCD on Minikube 🚀

This project demonstrates a complete GitOps workflow using:

✅ Kubernetes (via Minikube)

✅ ArgoCD for continuous deployment from Git

✅ GitHub to store Kubernetes manifests

✅ Docker and VS Code for development

✅ Windows PC setup

It’s designed for beginners to help learn modern DevOps practices through hands-on implementation.

🧠 What is GitOps?

GitOps is a modern way of managing infrastructure and application deployment using Git as the source of truth. Instead of manually applying Kubernetes changes, you push changes to Git — and tools like ArgoCD automatically apply those changes to your cluster.

🌀 Benefits:

Version-controlled infrastructure

Faster rollbacks

Better collaboration

Consistent environments

📦 Tech Stack
Tool	Purpose
Minikube	Local Kubernetes Cluster
ArgoCD	GitOps Continuous Delivery Tool
GitHub	Stores deployment manifests
Docker	Required for Minikube + builds
VS Code	Editing YAML files & Git work
🛠️ Prerequisites

Make sure you have the following installed on your Windows machine:

Docker Desktop

Minikube

kubectl

Git

VS Code

🚀 Getting Started

Follow these steps to run everything locally.

1. Start Minikube

Open terminal (PowerShell or VS Code):

minikube start --driver=docker


Verify Kubernetes is running:

kubectl get nodes

2. Install ArgoCD

Create the namespace:

kubectl create namespace argocd

Install ArgoCD in the cluster:

kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml


Wait for pods to be running:

kubectl get pods -n argocd

3. Access ArgoCD UI

Expose ArgoCD server:

kubectl port-forward svc/argocd-server -n argocd 8080:443

Open: https://localhost:8080

Login credentials:

Username: admin

Password:

kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 --decode

4. Fork or Clone This Repo

Clone this GitHub repo and explore the folder:

git clone https://github.com/Cloud-with-sam/Gitops-project-2
cd argo-demo-app

📁 Folder Structure:

Gitops with kubernetes/
│
├── deployment.yaml
├── service.yaml

5. Deploy App via ArgoCD

In ArgoCD UI → click "New App":

Fill the following:

Field	Value
App Name	demo-app
Repo URL	https://github.com/Cloud-with-sam/Gitops-project-2

Revision	main
Path	k8s
Cluster	https://kubernetes.default.svc

Namespace	default

Click → Create → then Sync ✅

You should see your app (Nginx) deployed.

6. View the App in Browser

Expose the service:

minikube service demo-service


A browser window will open showing the NGINX welcome page.

7. Test GitOps Flow

Make a change in k8s/deployment.yaml:

Change:

image: nginx:latest

To:

image: nginx:1.25

Commit and push:

git add .
git commit -m "Update NGINX version"
git push

Back in ArgoCD UI → you'll see the app is OutOfSync
Click → Sync → and the new version will be deployed

✅ Alternatively, Enable Auto-Sync to do this automatically

📸 Screenshots
<img width="1919" height="1076" alt="Screenshot 2025-10-16 235608" src="https://github.com/user-attachments/assets/fb7fb9e3-e0fe-4fdf-96c6-a2d21483da40" />


ArgoCD UI showing synced app

Terminal with kubectl commands

App (Nginx) running in browser

✨ Bonus: Enable Auto Sync

Edit your app in ArgoCD:

Enable ✅ Auto-Sync

Now any push to GitHub will auto-deploy

📌 Summary

You created a local Kubernetes cluster with Minikube

Installed ArgoCD for GitOps

Stored Kubernetes manifests in GitHub

Set up ArgoCD to auto-deploy from Git

Changed app → committed → auto-deployed via GitOps 🎯

📚 Learning Resources

ArgoCD Docs: https://argo-cd.readthedocs.io/

Kubernetes Docs: https://kubernetes.io/docs/home/

GitOps Explained: https://www.gitops.tech/

💡 What You Can Do Next

Add more apps (multi-service deployment)

Enable Argo Rollouts for blue-green/canary

Use private repo and SSH keys

Integrate CI/CD pipelines (GitHub Actions)

🙌 Author - Samarth Sharma

Built with ❤️ by a beginner for beginners.

Want help or feedback? Open an issue or discussion in this repo!
