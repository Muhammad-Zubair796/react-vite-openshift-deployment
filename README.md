# Deploying React (Vite) on Red Hat OpenShift 🚀

![React](https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB)
![Vite](https://img.shields.io/badge/vite-%23646CFF.svg?style=for-the-badge&logo=vite&logoColor=white)
![OpenShift](https://img.shields.io/badge/Red%20Hat%20OpenShift-EE0000?style=for-the-badge&logo=redhat&logoColor=white)
![NodeJS](https://img.shields.io/badge/node.js-6DA55F?style=for-the-badge&logo=node.js&logoColor=white)

A complete, step-by-step guide to deploying a modern React application (built with Vite) onto an Enterprise Kubernetes cluster using Red Hat OpenShift. 

This repository contains a working React To-Do List and serves as a reference architecture for configuring Vite, handling OpenShift Node.js builder environments, and setting up secure Edge Routes.

## 📸 Deployment Screenshots

*(Terminal output and build process on OpenShift)*
![OpenShift Terminal 1](./todo1.png)
![OpenShift Terminal 2](./todo2.PNG)

## 🛠️ Configuration Requirements

To deploy a Vite React app on OpenShift, two minor configurations are required in your source code:

**1. Update `package.json`**
OpenShift requires applications to bind to `0.0.0.0` and defaults to port `8080`. Add this script:
```json
"scripts": {
  "openshift": "vite --host 0.0.0.0 --port 8080"
}
```

**2. Update `vite.config.js`**
To prevent Vite from blocking the OpenShift URL, allow all hosts:
```javascript
export default defineConfig({
  plugins: [react()],
  server: {
    allowedHosts: true
  }
})
```

## 🚀 Step-by-Step Deployment Guide

You can deploy this directly from the OpenShift Web Terminal using the `oc` CLI.

### 1. Create the Application
Use the Node.js Source-to-Image (S2I) builder and point it to your repository. We use `-e NPM_RUN=openshift` to trigger our custom script.
```bash
oc new-app nodejs~https://github.com/YOUR_USERNAME/YOUR_REPO_NAME \
  --context-dir=to-do-list \
  -e NPM_RUN=openshift \
  --name=todo-app
```

### 2. Prevent Dev-Dependency Pruning
By default, OpenShift deletes `devDependencies` (which includes Vite) after building. We must tell OpenShift to keep them so the app can run:
```bash
oc set env bc/todo-app NPM_CONFIG_PRODUCTION=false
```

### 3. Rebuild the Application
Apply the new environment variables by triggering a new build:
```bash
oc start-build todo-app
```
*Watch the build progress:*
```bash
oc logs -f bc/todo-app
```

### 4. Create a Secure HTTPS Route
Modern browser features (like `crypto.randomUUID()`) require a secure context. Instead of a standard HTTP route, create an **Edge Route** to automatically provision an HTTPS certificate:
```bash
oc create route edge --service=todo-app
```

### 5. Get Your Live URL
Retrieve your public web address:
```bash
oc get route todo-app
```
*Copy the URL under `HOST/PORT`, add `https://` to the front, and your app is live!*

## 🐛 Common Troubleshooting

* **CrashLoopBackOff / Vite not found:** You forgot to set `NPM_CONFIG_PRODUCTION=false`. OpenShift deleted Vite before starting the app.
* **Blank White Screen on Submit:** If your app uses `crypto.randomUUID()`, it will crash on an `http://` connection. Ensure you exposed the app using `oc create route edge` to get an `https://` URL.
* **Blocked Request Error:** Ensure `allowedHosts: true` is set in your `vite.config.js` server block.

## 👨‍💻 Author
Deployed and documented by **Muhammad Zubair**.
