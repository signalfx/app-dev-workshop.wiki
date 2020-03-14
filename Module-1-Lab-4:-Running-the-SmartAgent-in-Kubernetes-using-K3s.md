## Step 1: Let’s bake some K8s 🍰
1. Install Multipass for your OS - https://multipass.run/. On a Mac you can also install via `brew` e.g. `brew cask install multipass`

2. Download the App Dev Workshop master zip file, unzip the file and change into the app-dev-workshop-master directory
   ```bash
   curl -LO https://github.com/signalfx/app-dev-workshop/archive/master.zip
   unzip master.zip
   cd app-dev-workshop-master
   ```

3. Launch the Multipass instance which will run Kubernetes. **Note:** Use `[YOUR-INITIALS]-k3s` this is so the value of the instance hostname is unique e.g. `rwc-k3s`
   ```bash
   multipass launch --name [YOUR-INITIALS]-k3s --cloud-init cloud-init-k3s.yaml --cpus=2 --mem=2G
   ```

4. Once the instance has been successfully created shell into it.
   ```bash
   multipass shell [YOUR-INITIALS]-k3s
   ```
---

## Step 2: I’ve got the key, I’ve got the secret 🔑
1. You will need to obtain your Access Token from the SignalFx UI once Kubernetes is running. You will then need to create a secret using `kubectl` and store it within Kubernetes.  You can find your Access Token by clicking on your profile icon on the top right of the SignalFx UI. Then select _**Organisation Settings → Access Tokens**_.  Expand the Default token, then click on _**Show Token**_ to expose your token. Click the _**Copy**_ button which will copy it to your clipboard.
![Access Token](https://github.com/signalfx/app-dev-workshop/blob/master/screenshots/m1-l4-access-token.png)

2. Within the shell session for the k3s VM create the secret and remember to replace `<YOUR_ACCESS_TOKEN>` with the one in your clipboard!
   ```
   kubectl create secret generic --from-literal access-token=<YOUR_ACCESS_TOKEN> signalfx-agent
   ```

3. Confirm the secret was created by running `kubectl get secrets`, you should get an output similar to below
   ```
   kubectl get secrets
   ```

   ```
   NAME                  TYPE                                  DATA   AGE
   default-token-6dqkx   kubernetes.io/service-account-token   3      44m
   signalfx-agent        Opaque                                1      3s
   ```

---

## Step 3: Deploy an agent (not 007)! 🕷️- der
1. Still within the k3s shell session, change into the signalfx-agent directory
   ```bash
   cd ~/workshop/k3s/signalfx-agent
   ```
   You should have the following 5 files which we will use to deploy Kubernetes.
   ```
   ubuntu@rwc-k3s:~/workshop/k3s/signalfx-agent$ ls -l
   total 20
   -rw-r--r-- 1 ubuntu ubuntu 1420 Jan 21 17:26 clusterrole.yaml
   -rw-r--r-- 1 ubuntu ubuntu  368 Jan 21 17:26 clusterrolebinding.yaml
   -rw-r--r-- 1 ubuntu ubuntu 3205 Jan 21 17:26 configmap.yaml
   -rw-r--r-- 1 ubuntu ubuntu 2281 Jan 21 17:26 daemonset.yaml
   -rw-r--r-- 1 ubuntu ubuntu  162 Jan 21 17:26 serviceaccount.yaml
   ```

2. Edit `configmap.yaml` and update the following settings:

   a. signalFxRealm parameter on line #13 to match the Realm for your SignalFx account, the default is us1.  You can confirm which Realm you using from the 'My Profile' page in the SignalFx UI.
![Realm](https://github.com/signalfx/app-dev-workshop/blob/master/screenshots/m1-l4-realm.png)

   b. kubernetes_cluster parameter on line #29 -  This will be the name of the Kubernetes Cluster displayed in the SignalFx UI - Note: Use `[YOUR-INITIALS]-SFX-WORKSHOP`, this is so the value of the `kubernetes_cluster` is unique
   ```yaml
   --- 
   # Source: signalfx-agent/templates/configmap.yaml
   apiVersion: v1
   kind: ConfigMap
   metadata:
     name: signalfx-agent
     labels:
       app: signalfx-agent
   data:
     agent.yaml: |
       signalFxAccessToken: ${SFX_ACCESS_TOKEN}
 
       signalFxRealm: us1
 
       etcPath: /hostfs/etc
       procPath: /hostfs/proc
 
       intervalSeconds: 10
 
       cluster: SFX-WORKSHOP
 
       logging:
         level: info
 
       globalDimensions:
         kubernetes_cluster: [YOUR-INITIALS]-SFX-WORKSHOP
 
       sendMachineID: false
   ```

3. Apply the configuration to Kubernetes by running the cat *.yaml | kubectl apply -f -.  This will apply all the .yaml files contained within the directory, and you should see an output similar to below. Ensure all 5 files are reported as being created correctly
   ```
   cat *.yaml | kubectl apply -f -
   ```
 
   ```
   clusterrole.rbac.authorization.k8s.io/signalfx-agent created
   clusterrolebinding.rbac.authorization.k8s.io/signalfx-agent created
   configmap/signalfx-agent created
   daemonset.apps/signalfx-agent created
   serviceaccount/signalfx-agent created
   ```

4. OPTIONAL: Installing the agent using Helm chart. Add the SignalFx Helm chart repository to Helm.
   ```
   helm repo add signalfx https://dl.signalfx.com/helm-repo
   ```

5. Ensure the latest state of the repository
   ```
   helm repo update
   ```

6. Install the Smart Agent chart with the following configuration values for the chart
   ```
   helm install --set signalFxAccessToken=[ACCESS_TOKEN] --set clusterName=SFX-WORKSHOP --set kubernetesClusterName=[YOUR_INITIALS]-SFX-WORKSHOP --set kubeletAPI.url=https://localhost:10250  --set signalFxRealm=us1  --set gatherDockerMetrics=false signalfx-agent signalfx/signalfx-agent
   ```

7. You can monitor the progress of the deployment by running kubectl get pods which should typically report a new pod is up and running after about 30 seconds. Ensure the status is reported as Running before continuing.
   ```
   kubectl get pods
   ```
 
   ```
   NAME                   READY   STATUS    RESTARTS   AGE
   signalfx-agent-66tvr   1/1     Running   0          7s
   ```

8. Ensure there are no errors tailing the logs from the Smart Agent pod. Replace the pod name, with the one discovered in Step #4 above.
   ```
   kubectl logs -f signalfx-agent-xxxx
   ```

9. In the SignalFx UI, got to Dashboards → Kubernetes and open the K8s Clusters dashboard to ensure metrics are being sent. (Might take up to 5m for these charts to update as they are 5m resolution charts).
![K8S Clusters Dashboard Link](https://github.com/signalfx/app-dev-workshop/blob/master/screenshots/m1-l4-k8s-clusters.png)

10. Use the dashboard filter to narrow down to your K8s cluster e.g. `kubernetes_cluster: [YOUR-INITIALS]-SFX-WORKSHOP`
![K8S Clusters Filter](https://github.com/signalfx/app-dev-workshop/blob/master/screenshots/m1-l4-k8s-clusters-filter.png)

---
## Step 4: Start your NGINX! 🏎️
1. Still within the k3s shell session, change into the nginx directory
   ```bash
   cd ~/workshop/k3s/nginx
   ```
2. You should have the following two files which we will use to deploy an NGINX Cluster
   ```
   ubuntu@rwc-k3s:~/workshop/k3s/nginx$ ls -l
   total 8
   -rw-r--r-- 1 ubuntu ubuntu  609 Jan 21 17:26 nginx-deployment.yaml
   -rw-r--r-- 1 ubuntu ubuntu 2153 Jan 21 17:26 nginx.conf
   ```

3. Create an NGINX configmap using the nginx.conf file
   ```
   kubectl create configmap nginxconfig --from-file=nginx.conf
   ```

4. Create the NGINX deployment
   ```
   kubectl create -f nginx-deployment.yaml
   ```

5. Validate the deployment has been successful and that the NGINX pods are running, it should only take around 20 seconds for the pods to transition into a Running state
   ```
   kubectl get pods
   ```

   ```
   NAME                               READY   STATUS    RESTARTS   AGE
   signalfx-agent-n7nz2               1/1     Running   0          11m
   nginx-deployment-f96cf6966-jhmjp   1/1     Running   0          21s
   nginx-deployment-f96cf6966-459vf   1/1     Running   0          21s
   nginx-deployment-f96cf6966-vrnfc   1/1     Running   0          21s
   nginx-deployment-f96cf6966-7z4tm   1/1     Running   0          21s
   ```

6. Next we need to expose port 80 (HTTP)
   ```
   kubectl create service nodeport nginx --tcp=80:80
   ```

   ```
   service/nginx created
   ```

7. Run `kubectl get svc` then make a note of the port number allocated to NGINX (the 3xxxx port)
   ```
   kubectl get svc
   ```

   ```
   NAME         TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)        AGE
   kubernetes   ClusterIP   10.96.0.1      <none>        443/TCP        9m3s
   nginx        NodePort    10.110.36.62   <none>        80:30995/TCP   8s
   ```

8. Using the 3xxxx port reported from **Step #6** above, use Apache Benchmark (ab) to create some traffic to light up your SignalFx NGINX dashboard. Run this a couple of times!
   ```
   ab -n1000 -c20 http://localhost:3xxxx//
   ```

   ```
   This is ApacheBench, Version 2.3 <$Revision: 1826891 $>
   Copyright 1996 Adam Twiss, Zeus Technology Ltd, http://www.zeustech.net/
   Licensed to The Apache Software Foundation, http://www.apache.org/
 
   Benchmarking localhost (be patient)
   Completed 100 requests
   ...
   Completed 1000 requests
   Finished 1000 requests
 
   Server Software:        nginx/1.8.1
   Server Hostname:        localhost
   Server Port:            30995...
   ```

9. Validate you are seeing metrics in the UI by going to _**Dashboards → NGINX → NGINX Servers**_ Tip: you can again apply the filter kubernetes_cluster: [YOUR-INITIALS]-SFX-WORKSHOP to focus on only your containers.

Once you are finished please proceed to [Lab 5: Monitoring as Code with Detectors](https://github.com/signalfx/app-dev-workshop/wiki/Module-1-Lab-5:-Monitoring-as-Code-with-Detectors)