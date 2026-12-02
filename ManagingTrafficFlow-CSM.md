# Managing Traffic Flow with CSM

DRAFT v1 - not yet run in a live lab. Paste the blocks in order into Cloud Shell, one at a time, and wait for each to finish. Everything runs in one Cloud Shell tab; you do not need the lab's second tab.

## Known lab traps/bugs (read first)

1. The lab sets `CLUSTER_ZONE="Zone added at lab start"`, a placeholder. Setup reads the real zone from the existing cluster named `gke`.
2. The mesh can take up to 15 minutes to provision, and Bookinfo is deployed by a background script only after that. Start Task 3 too early and the gateway pods fail to pull `image: auto`, or there is no app to route to. Block 2 waits for both.
3. STOP before every cleanup. Tasks 7, 8 and 9 each end with `kubectl delete -f virtual-service-all-v1.yaml`, which removes the very rule the checkpoint is about, and the lab puts Check my progress after the delete. In this file you check first, then clean up. If a check fails before cleanup, run the cleanup and click again.
4. The lab's sed line (`s#istio\.io/v1#istio\.io/v1alpha3#g`) breaks the file if you run it twice: v1alpha3 becomes v1alpha3alpha3 and kubectl rejects it. The sed used here is safe to re-run.
5. The lab's plain `wget` saves a second copy as `file.yaml.1` when re-run, and kubectl then applies the old one. The wget used here overwrites.
6. The lab keeps siege running in tab 1 and works in tab 2, with variables re-typed in each tab. Here siege runs in the background for 60 minutes and values live in files, so one tab is enough. Stop it with `pkill siege` before Task 10 (block 10a does that).
7. The long gateway YAML is split into three short pastes with a line count after each, because one long paste often gets garbled.
8. The Service Mesh dashboard lags 1-5 minutes and needs a page refresh. None of the dashboard steps are scored; do not spend lab time waiting for charts.
9. Watch the countdown at the top of the lab, not the advertised 1 hour 30 minutes. Ten tasks is a lot; do the scored blocks first and look at the dashboard if time is left.
10. The checker lags. If Check my progress stays red, wait 30-60 seconds and click again. Every block is safe to re-run.

## Setup

```bash
gcloud config get-value project > ~/project
gcloud container clusters list --filter="name=gke" --format="value(location)" > ~/zone
gcloud container clusters get-credentials gke --location `cat ~/zone` --project `cat ~/project`
gcloud container clusters list
echo project: `cat ~/project` zone: `cat ~/zone`
```

You should see the cluster gke with STATUS RUNNING, then your project and the zone. Task 1 in the lab is reading only.

## Task 2. Wait for the mesh and for Bookinfo (up to 15 minutes)

```bash
for NUM in {1..80} ; do
  gcloud container fleet mesh describe --project `cat ~/project` | grep "Revision ready for use: asm-managed" && break
  echo waiting for the mesh
  sleep 15
done
for NUM in {1..40} ; do
  [ `kubectl get deployments --no-headers 2>/dev/null | wc -l` -ge 6 ] && break
  echo waiting for Bookinfo
  sleep 10
done
kubectl wait --for=condition=available deployment --all --timeout=300s
kubectl get pods
```

You should see "Revision ready for use: asm-managed", then six pods, each READY 2/2 and Running. The second container in each pod is the mesh proxy. No checkpoint.

## Task 3. Install Gateways to enable ingress

### 3a. Namespace for the gateway

```bash
kubectl create namespace ingress
kubectl label namespace ingress istio-injection- istio.io/rev=asm-managed --overwrite
kubectl get namespace ingress -L istio.io/rev
```

You should see ingress with REV asm-managed. "label not found" is fine.

### 3b. Gateway file, part 1 of 3

```bash
cd ~
cat > ingress.yaml <<'EOF'
apiVersion: v1
kind: ServiceAccount
metadata:
  name: istio-ingressgateway
  namespace: ingress
---
apiVersion: v1
kind: Service
metadata:
  name: istio-ingressgateway
  namespace: ingress
  labels:
    app: istio-ingressgateway
    istio: ingressgateway
spec:
  ports:
    - name: status-port
      port: 15021
      protocol: TCP
      targetPort: 15021
    - name: http2
      port: 80
      targetPort: 8080
    - name: https
      port: 443
      targetPort: 8443
  selector:
    istio: ingressgateway
    app: istio-ingressgateway
  type: LoadBalancer
---
EOF
wc -l ingress.yaml
```

You should see 31.

### 3b. Gateway file, part 2 of 3

```bash
cd ~
cat >> ingress.yaml <<'EOF'
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: istio-ingressgateway
  namespace: ingress
rules:
  - apiGroups:
      - ""
    resources:
      - secrets
    verbs:
      - get
      - watch
      - list
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: istio-ingressgateway
  namespace: ingress
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: istio-ingressgateway
subjects:
  - kind: ServiceAccount
    name: istio-ingressgateway
---
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: istio-ingressgateway
  namespace: ingress
spec:
  maxUnavailable: 1
  selector:
    matchLabels:
      istio: ingressgateway
      app: istio-ingressgateway
---
EOF
wc -l ingress.yaml
```

You should see 71.

### 3b. Gateway file, part 3 of 3

```bash
cd ~
cat >> ingress.yaml <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: istio-ingressgateway
  namespace: ingress
spec:
  replicas: 1
  selector:
    matchLabels:
      app: istio-ingressgateway
      istio: ingressgateway
  template:
    metadata:
      annotations:
        inject.istio.io/templates: gateway
      labels:
        app: istio-ingressgateway
        istio: ingressgateway
    spec:
      containers:
        - name: istio-proxy
          image: auto
      serviceAccountName: istio-ingressgateway
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: istio-ingressgateway
  namespace: ingress
spec:
  maxReplicas: 5
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 80
  minReplicas: 3
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: istio-ingressgateway
EOF
wc -l ingress.yaml
grep -c "^kind:" ingress.yaml
```

You should see 114, then 7. If either number is different, run `rm ~/ingress.yaml` and redo the three parts.

### 3c. Deploy the gateway pods and service

```bash
kubectl apply -n ingress -f ~/ingress.yaml
kubectl rollout status deployment istio-ingressgateway -n ingress --timeout=300s
kubectl get pod,service -n ingress
```

You should see "successfully rolled out", gateway pods Running, and a LoadBalancer service. If pods are stuck in ImagePullBackOff, run `kubectl rollout restart deployment istio-ingressgateway -n ingress`.

### 3d. Gateway and VirtualService

```bash
cd ~
cat > bookinfo-gateway.yaml <<'EOF'
apiVersion: networking.istio.io/v1alpha3
kind: Gateway
metadata:
  name: bookinfo-gateway
  namespace: ingress
spec:
  selector:
    istio: ingressgateway
  servers:
  - port:
      number: 80
      name: http
      protocol: HTTP
    hosts:
    - "*"
EOF
cat > bookinfo-vs.yaml <<'EOF'
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: bookinfo
  namespace: default
spec:
  hosts:
  - "*"
  gateways:
  - ingress/bookinfo-gateway
  http:
  - match:
    - uri:
        exact: /productpage
    - uri:
        prefix: /static
    - uri:
        exact: /login
    - uri:
        exact: /logout
    - uri:
        prefix: /api/v1/products
    route:
    - destination:
        host: productpage
        port:
          number: 9080
EOF
kubectl apply -f bookinfo-gateway.yaml
kubectl apply -n default -f bookinfo-vs.yaml
kubectl get gateways.networking.istio.io -n ingress
kubectl get virtualservice -n default
```

You should see bookinfo-gateway in the ingress namespace and a VirtualService named bookinfo pointing at ingress/bookinfo-gateway. The Gateway opens port 80 at the edge; the VirtualService decides which paths reach productpage.

### 3e. Save the external IP and test

```bash
for NUM in {1..30} ; do
  kubectl get svc -n ingress istio-ingressgateway -o jsonpath='{.status.loadBalancer.ingress[0].ip}' > ~/gwip
  test -s ~/gwip && break
  echo waiting for external IP
  sleep 10
done
kubectl get pod -l app=ratings -o jsonpath='{.items[0].metadata.name}' > ~/ratingspod
kubectl exec `cat ~/ratingspod` -c ratings -- curl -s productpage:9080/productpage | grep -o "<title>.*</title>"
curl -s -I http://`cat ~/gwip`/productpage | head -3
echo Open in your browser: http://`cat ~/gwip`/productpage
```

You should see `<title>Simple Bookstore App</title>`, then `HTTP/1.1 200 OK`, then the browser link. If curl fails, the load balancer is still starting; wait a minute and paste again.

Check my progress: Install Gateways to enable ingress.

### 3f. Background traffic for the dashboard

```bash
sudo apt-get install -y siege > /dev/null 2>&1
nohup siege -t 60M http://`cat ~/gwip`/productpage > /dev/null 2>&1 &
sleep 3
pgrep -c siege
```

You should see 1 (siege is running in the background). It stops by itself after 60 minutes.

## Task 4. Dashboard: routing to multiple versions (console, not scored)

Navigation menu > Kubernetes Engine > Service Mesh. Click productpage > Connected Services > Outbound to see what it calls. Click reviews > Infrastructure or Traffic: traffic is spread evenly over v1, v2 and v3, because nothing is steering it yet. Open the Bookinfo link and refresh: the stars change between none, black and red.

## Task 5. Destination rules for all versions

```bash
cd ~
wget -q -O destination-rule-all.yaml https://raw.githubusercontent.com/istio/istio/master/samples/bookinfo/networking/destination-rule-all.yaml
sed -i 's#^apiVersion: networking.istio.io/v1.*#apiVersion: networking.istio.io/v1alpha3#' destination-rule-all.yaml
kubectl apply -f destination-rule-all.yaml
kubectl get destinationrules
```

You should see four destination rules: details, productpage, ratings, reviews. A destination rule gives names (subsets v1, v2, v3) to the versions of a service. Nothing changes in the traffic yet; you have only named the targets.

Check my progress: Apply destination rules.

## Task 6. Route everything to v1

```bash
cd ~
wget -q -O virtual-service-all-v1.yaml https://raw.githubusercontent.com/istio/istio/master/samples/bookinfo/networking/virtual-service-all-v1.yaml
sed -i 's#^apiVersion: networking.istio.io/v1.*#apiVersion: networking.istio.io/v1alpha3#' virtual-service-all-v1.yaml
kubectl apply -f virtual-service-all-v1.yaml
kubectl get virtualservices
```

You should see five virtual services: bookinfo plus details, productpage, ratings, reviews. Refresh the Bookinfo page a few times: no stars, every time. All reviews traffic now goes to v1, which does not call ratings.

Check my progress: Apply virtual services.

## Task 7. Route one user (jason) to v2

```bash
cd ~
wget -q -O virtual-service-reviews-test-v2.yaml https://raw.githubusercontent.com/istio/istio/master/samples/bookinfo/networking/virtual-service-reviews-test-v2.yaml
sed -i 's#^apiVersion: networking.istio.io/v1.*#apiVersion: networking.istio.io/v1alpha3#' virtual-service-reviews-test-v2.yaml
kubectl apply -f virtual-service-reviews-test-v2.yaml
kubectl get virtualservice reviews -o yaml | grep -A3 "end-user"
```

You should see the end-user header match with `exact: jason`. In the Bookinfo page click Sign in, user name jason, any password: black stars appear. Sign out and they are gone. The rule matches a request header, so one user gets v2 while everyone else stays on v1.

Check my progress: User-Specific Routing Configuration.

Click the check now, before the cleanup block (trap 3).

Optional, for the dashboard only (5 minutes of traffic signed in as jason):

```bash
curl -s -c ~/cookies.txt -F "username=jason" -L -X POST http://`cat ~/gwip`/login > /dev/null
grep -Eo "session.*" ~/cookies.txt | tr '\t' ' ' | cut -d' ' -f1 > ~/cname
grep -Eo "session.*" ~/cookies.txt | tr '\t' ' ' | cut -d' ' -f2 > ~/cvalue
nohup siege -c 5 -t 5M http://`cat ~/gwip`/productpage --header "Cookie: `cat ~/cname`=`cat ~/cvalue`" > /dev/null 2>&1 &
```

Cleanup, after the check is green:

```bash
kubectl delete -f ~/virtual-service-all-v1.yaml --ignore-not-found
kubectl get virtualservices
```

You should see only bookinfo left.

## Task 8. Shift traffic gradually from v1 to v3

### 8a. Start from v1, then 50/50

```bash
cd ~
kubectl apply -f ~/virtual-service-all-v1.yaml
wget -q -O virtual-service-reviews-50-v3.yaml https://raw.githubusercontent.com/istio/istio/master/samples/bookinfo/networking/virtual-service-reviews-50-v3.yaml
sed -i 's#^apiVersion: networking.istio.io/v1.*#apiVersion: networking.istio.io/v1alpha3#' virtual-service-reviews-50-v3.yaml
kubectl apply -f virtual-service-reviews-50-v3.yaml
kubectl get virtualservice reviews -o yaml | grep -B2 "weight:"
```

You should see two destinations, v1 and v3, each with weight 50. Refresh Bookinfo: about half the time no stars, half the time red stars.

### 8b. Finish the move: 100% to v3

```bash
cd ~
wget -q -O virtual-service-reviews-v3.yaml https://raw.githubusercontent.com/istio/istio/master/samples/bookinfo/networking/virtual-service-reviews-v3.yaml
sed -i 's#^apiVersion: networking.istio.io/v1.*#apiVersion: networking.istio.io/v1alpha3#' virtual-service-reviews-v3.yaml
kubectl apply -f virtual-service-reviews-v3.yaml
kubectl get virtualservice reviews -o yaml | grep "subset:"
```

You should see `subset: v3`. Refresh Bookinfo: red stars every time. This is a canary rollout done with routing weights, not by scaling pods up and down.

Check my progress: Migrate traffic from v1 to v3.

Click the check now, then clean up:

```bash
kubectl delete -f ~/virtual-service-all-v1.yaml --ignore-not-found
```

## Task 9. Timeouts

### 9a. Send reviews to v2 and slow down ratings by 2 seconds

```bash
cd ~
kubectl apply -f ~/virtual-service-all-v1.yaml
cat > reviews-v2.yaml <<'EOF'
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: reviews
spec:
  hosts:
  - reviews
  http:
  - route:
    - destination:
        host: reviews
        subset: v2
EOF
cat > ratings-delay.yaml <<'EOF'
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: ratings
spec:
  hosts:
  - ratings
  http:
  - fault:
      delay:
        percent: 100
        fixedDelay: 2s
    route:
    - destination:
        host: ratings
        subset: v1
EOF
kubectl apply -f reviews-v2.yaml
kubectl apply -f ratings-delay.yaml
```

Refresh Bookinfo: it still works, with black stars, but every load takes about 2 seconds. You injected the delay on purpose.

### 9b. Give reviews a half-second timeout

```bash
cd ~
cat > reviews-timeout.yaml <<'EOF'
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: reviews
spec:
  hosts:
  - reviews
  http:
  - route:
    - destination:
        host: reviews
        subset: v2
    timeout: 0.5s
EOF
kubectl apply -f reviews-timeout.yaml
kubectl get virtualservice reviews -o yaml | grep "timeout:"
kubectl get virtualservice ratings -o yaml | grep "fixedDelay:"
```

You should see `timeout: 0.5s` and `fixedDelay: 2s`. Refresh Bookinfo: it answers in about 1 second and says product reviews are currently unavailable. Reviews gave up on the slow ratings call instead of making the user wait. (It is 1 second, not half, because productpage retries once.)

Check my progress: Add timeouts for rating service.

Click the check now, then clean up:

```bash
kubectl delete -f ~/virtual-service-all-v1.yaml --ignore-not-found
```

## Task 10. Circuit breakers

### 10a. Stop siege, apply the circuit breaker, start the test client

```bash
pkill siege
cd ~
kubectl apply -f ~/virtual-service-all-v1.yaml
cat > productpage-cb.yaml <<'EOF'
apiVersion: networking.istio.io/v1alpha3
kind: DestinationRule
metadata:
  name: productpage
spec:
  host: productpage
  subsets:
  - name: v1
    labels:
      version: v1
  trafficPolicy:
    connectionPool:
      tcp:
        maxConnections: 1
      http:
        http1MaxPendingRequests: 1
        maxRequestsPerConnection: 1
    outlierDetection:
      consecutive5xxErrors: 1
      interval: 1s
      baseEjectionTime: 3m
      maxEjectionPercent: 100
EOF
kubectl apply -f productpage-cb.yaml
kubectl apply -f https://raw.githubusercontent.com/istio/istio/release-1.9/samples/httpbin/sample-client/fortio-deploy.yaml
kubectl rollout status deployment fortio-deploy --timeout=300s
kubectl get pods -l app=fortio -o jsonpath='{.items[0].metadata.name}' > ~/fortiopod
echo fortio pod: `cat ~/fortiopod`
```

You should see "successfully rolled out" and a pod name starting fortio-deploy. The rule allows productpage one connection and one waiting request at a time.

### 10b. Trip the breaker

```bash
kubectl exec `cat ~/fortiopod` -c fortio -- /usr/bin/fortio load -c 2 -qps 0 -n 20 -loglevel Warning http://`cat ~/gwip`/productpage | grep "Code "
kubectl exec `cat ~/fortiopod` -c fortio -- /usr/bin/fortio load -c 3 -qps 0 -n 30 -loglevel Warning http://`cat ~/gwip`/productpage | grep "Code "
```

You should see two result sets of "Code 200" and "Code 503" lines. With 2 connections most requests pass; with 3, a large share return 503. Those 503s are the breaker refusing extra load so the service is not overwhelmed. Your percentages will differ from the lab's.

Check my progress: Add circuit breakers.

## Quiz

None in this lab.

## What you just did

A destination rule names the versions of a service. A virtual service decides who gets which version: everyone, one user, or a percentage. With the same two objects you also set a timeout so a slow dependency cannot hang the page, and a circuit breaker so a service refuses load it cannot handle. None of it touched the application code; the proxies next to each container did the work.
