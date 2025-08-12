# ELK Stack Quickstart on Kubernetes

A minimal, working deployment of the Elastic Stack (Elasticsearch, Logstash, Kibana, and Filebeat) for Kubernetes.  

## Prerequisites
- Kubernetes cluster (tested on k3s)
- `kubectl` with cluster admin access
- Sufficient cluster resources (~2 GB RAM minimum for Elasticsearch)

## Deployment

0. Apply crds and operators
```bash
kubectl create -f https://download.elastic.co/downloads/eck/2.2.0/crds.yaml
kubectl apply -f https://download.elastic.co/downloads/eck/2.2.0/operator.yaml
```

1. **Apply manifests**  
   Deploy the namespace and all Elastic Stack components:
```bash
kubectl apply -f ns.yaml \
     -f elasticsearch.yaml \
     -f kibana.yaml \
     -f logstash.yaml \
     -f filebeat.yaml \
     -f logstash-config.yaml
```

2. **Retrieve Elasticsearch password**

```bash
kubectl get secret -n elk quickstart-es-elastic-user \
     -o=jsonpath='{.data.elastic}' | base64 --decode; echo
```

3. **Access Kibana**
   Forward Kibana to your local machine:

```bash
kubectl port-forward -n elk service/quickstart-kb-http 5601
```

   Open [http://localhost:5601](http://localhost:5601) and log in with:

   * **Username:** `elastic`
   * **Password:** *(from step 2)*

4. **Set up a Data View in Kibana**

   * Navigate to **Analytics → Discover**
   * Click **Create data view**
   * Choose an index pattern (e.g., `logstash-*`)
   * Save and explore your logs

## Notes

* **Namespace:** All resources are deployed into the `elk` namespace (defined in `ns.yaml`).
* **Certificates:** Managed automatically by the Elastic Cloud on Kubernetes (ECK) operator.
* **Log Sources:** Filebeat is configured to read `/var/log/containers` from all nodes and drop logs from system namespaces.
* **JSON Detection:** Logstash attempts to parse JSON messages only when appropriate to avoid parsing errors.

## Inspiration

Based on:
[Setting Up ELK Stack on Kubernetes: A Step-by-Step Guide](https://surajsoni3332.medium.com/setting-up-elk-stack-on-kubernetes-a-step-by-step-guide-227690eb57f4)

Big Thanks to Shubham Soni!

---

![elk](image.png)
