## Before We Start - SignalFx Org Access
_An organisation needs to be pre-provisioned as a µAPM entitlement is required for the purposes of this module. Please contact someone from SignalFx to get a trial instance with µAPM enabled if you don’t have one already._

_To check if you have an organisation with µAPM enabled, just login to SignalFx and check that you have the µAPM tab on the top navbar next to Dashboards._

---

## Step 1: Deploy the Sock Shop application into K3s

To deploy the Sock Shop application into K3s apply the deployment

    **Input**
    ```
    cd apm/sockshop
    kubectl create ns sock-shop
    kubectl apply -f k8s/complete-demo.yaml
    ```

## Step 2: Take Sock Shop for a test drive

TODO: expose for browser via metallb?

Sock Shop should be running in your cluster and exposes services via cluster IP and port. Obtain the ip address for the front-end service.

    ```
    SOCKS_ENDPOINT=$(kubectl get svc front-end -n sock-shop -o jsonpath='{.spec.clusterIP}:{.spec.ports[0].port}')
    ```

Then send a 

    ```
    curl $SOCKS_ENDPOINT
    ```

and it should respond with HTML markup:

    ```
    ...
    </script>
    </body>
    
    </html>
    ```

## Step 3: Apply load on Sock Shop

Use a load test for sock shop.

    ```
    docker run --rm weaveworksdemos/load-test -d 5 -h $SOCKS_ENDPOINT -c 15 -r 1000
    ```

The parameter `-c` controls the amount of concurrent clients and `-r` the amount of requests sent. To apply continuous load just set `-r` to some higher number.