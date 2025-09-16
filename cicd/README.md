<!--
File: CICD/README.md
Purpose: Explain CI/CD pipeline files and how to apply them.
Note: Update namespaces and image references to match your project.
-->
#  change the namespace hotstar image according to your project

# CICD

This directory contains CI/CD pipeline configurations for the project.

## Files
- `hotstar-pipeline.yaml`: Defines the CI/CD pipeline for Hotstar deployment.

## Usage
Use these YAML files with your CI/CD tool (e.g., Jenkins, GitHub Actions, GitLab CI) to automate build and deployment processes.

## Apply command
```
oc apply -f hotstar-pipeline.yaml

```
2. Verify Deployment
Check that Kibana is running and exposed:
```bash
# Get pods (Kibana should be Running)
oc get pods -n yaswanth-arumulla-dev
```
```bash
# Get services (check for Kibana service)
oc get svc -n yaswanth-arumulla-dev
```
```bash
# Get route (to access Kibana UI externally, if defined in yaml)
oc get route -n yaswanth-arumulla-dev
```

1️⃣ List Tekton Pipelines
```bash
oc get pipelines.tekton.dev -n yaswanth-arumulla-dev
```
You should see:
```bash
NAME                     AGE
deploy-sample-pipeline   14m
```
This confirms your pipeline exists.

2️⃣ Start a PipelineRun
- You can create a PipelineRun directly using oc:


3️⃣ Check PipelineRun Status
```bash
oc get pipelineruns -n yaswanth-arumulla-dev
```
- `Succeeded` → Pipeline completed successfully
- `Running` → Pipeline is in progress
- `Failed` → Something went wrong

View logs:
```bash
oc logs -f pipelinerun/deploy-sample-pipeline-run-001 -n yaswanth-arumulla-dev
```
Verify the deployment:
```bash
oc get pods -n yaswanth-arumulla-dev
oc get svc -n yaswanth-arumulla-dev
oc get route -n yaswanth-arumulla-dev
```


Cleanup
```bash
# Delete the pipeline resources
oc delete -f hotstar-pipeline.yaml
```