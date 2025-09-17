# OpenShift Image Build Lab

This repository contains hands-on tasks to practice building container images and deploying applications in OpenShift using different build strategies.

## 📝 Instructions
- For each task, **create a new project** with the given name.
- Follow the steps carefully to build and deploy the application.
- At the end of each task, perform the common checks to ensure everything is working.

---

## Tasks

### Task 1: Build from Dockerfile (root repo)
- Create a new project named **hello-root**  
- Build an app named **html-root-app** from the Dockerfile at:  
  `https://github.com/kubearc/test-html-arg` 
- Expose the service of this app  

**Checks**
- ✅ Check the build pod logs  
- ✅ Check the ImageStream created by the build  
- ✅ Check the application pod created after the successful build  
- ✅ Try to access the route and verify it works  

---

### Task 2: Build from Dockerfile with Context Directory
- Create a new project named **hello-subdir**  
- Build an app named **html-subdir-app** from the Dockerfile in context directory `arg` of repo:  
  `https://github.com/kubearc/test-website`
- Expose the service  

**Checks**
- ✅ Check the build pod logs  
- ✅ Check the ImageStream created by the build  
- ✅ Check the application pod created after the successful build  
- ✅ Try to access the route and verify it works  

---

### Task 3: S2I Build with nginx base
- Create a new project named **hello-s2i**  
- Build an app named **html-nginx-app** using S2I with base image:  
  `registry.access.redhat.com/ubi8/nginx-120`  
- This repos containers `index.html` which will be added by the build automaticaly in document root of nginx.
  `https://github.com/kubearc/test-website` 
- Expose the service  

**Checks**
- ✅ Check the build pod logs  
- ✅ Check the ImageStream created by the build  
- ✅ Check the application pod created after the successful build  
- ✅ Try to access the route and verify it works  

---

### Task 4: Build with Containerfile and Build Environment Variable
- Create a new project named **hello-env**  
- Build an app named **html-env-app** from Containerfile in repo:  
  `https://github.com/kubearc/test-html-arg`
- Set build environment variable: `APP_VERSION=2.0.0`  
- Expose the service  

**Checks**
- ✅ Check the build pod logs  
- ✅ Check the ImageStream created by the build  
- ✅ Check the application pod created after the successful build  
- ✅ Try to access the route and verify it works  

---

### Task 5: Custom docker strategy Build and Start Manually
- Create a new project named **hello-testbuild**  
- Create a build named **testbuild** from repo:  
  `https://github.com/RedHatTraining/DO288-apps.git`  
- Use context directory: `php-hello-dockerfile`  
- Start the build manually, then deploy the app from it  
- Expose the service  

**Checks**
- ✅ Check the build pod logs  
- ✅ Check the ImageStream created by the build  
- ✅ Check the application pod created after the successful build  
- ✅ Try to access the route and verify it works  

---

## 🎯 Learning Outcomes
By completing these tasks, you will:
- Understand different OpenShift build strategies (Docker, S2I, Containerfile).
- Learn to work with context directories and build environment variables.
- Practice creating, starting, and verifying builds.
- Gain experience in exposing services and validating routes.
