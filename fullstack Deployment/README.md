<!--
File: FULLSTACK-DEPLOYMENT/README.md
Purpose: Document how to build and deploy the full stack app.
Note: Adjust namespaces and Git URLs for your environment.
-->
# FULLSTACK-DEPLOYMENT
#  change the namespace and git urls  according to your project

This directory contains deployment configurations for the full stack application.

## Files
- `build.yaml`: Build pipeline configuration for the application.
- `dc.yaml`: deployment configuration file.

## Usage
Use these files to build and deploy the full stack application. Refer to your CI/CD or orchestration tool documentation for details.

Run the commands one by one 
```
oc apply -f build.yaml
```
```
oc start-build flask-build --follow
```

```
oc apply -f dc.yaml

```
---

# PART A — 🔹 OpenShift Build & Deployment Workflow
1. Project Setup
```bash
# Check current user
oc whoami
```
```bash
# Switch to your project
oc project yaswanth-arumulla-dev
```
```bash
# If project does not exist, create it
oc new-project yaswanth-arumulla-dev
```

2. General Project Management
```bash
oc get projects                     # Get details of existing projects
oc delete all --all -n yaswanth-arumulla-dev   # Delete all resources in the namespace
oc get builds                       # List builds
oc get imagestreams                 # List imagestreams
```

3. Build Process
```bash
# Apply a BuildConfig (creates BuildConfig + ImageStream)
oc apply -f build.yaml -n yaswanth-arumulla-dev
(or)
oc apply -f build.yaml

# Start a build and stream logs
oc start-build nodejs-build --follow -n yaswanth-arumulla-dev
(or)
oc start-build nodejs-build --follow

# List all ImageStreams in a namespace
oc get is -n yaswanth-arumulla-dev

# Describe an ImageStream to see tags and image IDs
oc describe is nodejs-image -n yaswanth-arumulla-dev

# List images in the OpenShift internal registry
oc get imagestreamtags -n yaswanth-arumulla-dev
```
4. Deploy Process
```bash
# Apply a DeploymentConfig (from dc.yaml)
oc apply -f dc.yaml -n yaswanth-arumulla-dev
oc apply -f dc.yaml

# Check pods (should be created from deployment)
oc get pods -n yaswanth-arumulla-dev
oc get pod

# List services
oc get svc -n yaswanth-arumulla-dev
oc get svc

# List routes (to get external access URL)
oc get route -n yaswanth-arumulla-dev
oc get route
```
5. Access Your App
- Find the hostname from the route:
```bash
oc get route -n yaswanth-arumulla-dev
```
- Example output:
```bash
NAME          HOST/PORT                                     SERVICES    PORT
nodejs-app    nodejs-app-yaswanth-arumulla-dev.apps.cluster svc/nodejs-app   8080
```
- Access with:
```bash
curl http://<HOST/PORT>
```
## 🔹 Verification After Deploy
```bash
# Check project context
oc project -q
# should return:
yaswanth-arumulla-dev

# Verify build exists
oc get bc -n yaswanth-arumulla-dev

# Check if the build ran successfully
oc get builds -n yaswanth-arumulla-dev
oc logs -f build/nodejs-build-1 -n yaswanth-arumulla-dev

# Verify pods are running
oc get pods -n yaswanth-arumulla-dev

# Verify services are created
oc get svc -n yaswanth-arumulla-dev

# Verify routes (external URL)
oc get route -n yaswanth-arumulla-dev
```

##🔹 OpenShift Cleanup Workflow (Delete Everything)
1. Delete Builds & BuildConfigs
```bash
oc delete builds --all -n yaswanth-arumulla-dev
oc delete buildconfigs --all -n yaswanth-arumulla-dev
```
2. Delete Workloads & Services
```bash
oc delete builds --all -n yaswanth-arumulla-dev
oc delete buildconfigs --all -n yaswanth-arumulla-dev
```
3. Delete ImageStreams & Tags
```bash
oc delete imagestreams --all -n yaswanth-arumulla-dev
oc delete imagestreamtags --all -n yaswanth-arumulla-dev
```
4. Delete Configs, Secrets, PVCs, etc.
```bash
oc delete configmap --all -n yaswanth-arumulla-dev
oc delete secret --all -n yaswanth-arumulla-dev
oc delete route --all -n yaswanth-arumulla-dev
oc delete pvc --all -n yaswanth-arumulla-dev
oc delete rolebinding,role,sa --all -n yaswanth-arumulla-dev
oc delete networkpolicy --all -n yaswanth-arumulla-dev
```
5. Delete the Entire Project (Namespace)
- This is the quickest and cleanest way to wipe everything:
```bash
oc delete project yaswanth-arumulla-dev
```
⚠️ Note: Project deletion may take a few minutes. Run:
```bash
oc get projects
```

