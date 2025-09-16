<!--
File: MONITORING/README.md
Purpose: Explain monitoring configs (Kibana, etc.) and how to apply them.
Note: Ensure namespaces match your OpenShift project.
-->
# MONITORING

This directory contains monitoring and observability configurations.

## Files
- `kibana-deploy.yaml`: Deployment configuration for Kibana (monitoring dashboard).

## Usage
Apply these files to your Kubernetes cluster or monitoring stack to deploy Kibana and related monitoring tools.

Apply command

```
oc apply -f kibana-deploy.yaml
```
1. Deploy Kibana
Apply the manifest in your project (replace namespace if needed):
```bash
oc project yaswanth-arumulla-dev
oc apply -f kibana-deploy.yaml -n yaswanth-arumulla-dev
(or)
oc apply -f kibana-deploy.yaml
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
If a route is not defined in kibana-deploy.yaml, you can create one manually:
```bash
oc expose svc/kibana -n yaswanth-arumulla-dev
oc get route kibana -n yaswanth-arumulla-dev
```
Open the HOST/PORT in your browser to access Kiba
```bash
#example
http://kibana-yaswanth-arumulla-dev.apps.rm2.thpm.p1.openshiftapps.com/app/integrations/browse
```
3. Logs (Optional)
Check Kibana pod logs for troubleshooting:
```bash
oc logs -f deployment/kibana -n yaswanth-arumulla-dev
```
🧹 Cleanup
To remove Kibana and its resources:
```bash
oc delete -f kibana-deploy.yaml -n yaswanth-arumulla-dev
```
Or if you want to remove everything in the namespace:
```bash
oc delete all --all -n yaswanth-arumulla-dev
```


---

# Creating an Index Pattern in Kibana

Follow these steps to create an index pattern and view logs in Kibana.

---

## 1. Open Kibana
Go to your Kibana instance in a web browser.

---

## 2. Navigate to Discover
- Click **Discover** in the left-hand menu.

---

## 3. Create Index Pattern
- If no index pattern exists, Kibana will prompt you to create one.
- Click **Create index pattern**.

---

## 4. Specify Index Pattern
- **Name:** Enter your index pattern.  
  - Use `*` as a wildcard to match multiple indices.  
  - Example: `logstash-*` or `*`.
- **Timestamp Field:** Select the field representing time, usually `@timestamp`.  

---

## 5. Create the Index Pattern
- Click **Create index pattern** (or **Next step → Create**, depending on Kibana version).

---

## 6. View Logs
- Return to **Discover**.
- Select your newly created index pattern from the dropdown.
- You should now see your logs and can filter/search by time and other fields.

---

## Tips / Common Issues
- Ensure the index exists in Elasticsearch; otherwise, Kibana cannot create a pattern.
- Check the **time range** in the top-right corner if logs aren’t visible.
- Using `*` matches all indices, which may impact performance on large clusters.

---

## Optional: Updating Index Pattern
- If new fields appear in logs, you may need to refresh the index pattern:
  1. Go to **Stack Management → Index Patterns**.
  2. Select your index pattern.
  3. Click **Refresh field list**.

