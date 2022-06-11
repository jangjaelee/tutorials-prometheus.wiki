---

2022.06. 이장재    📧 cine0831@gmail.com     📂 [https://github.com/jangjaelee](https://github.com/jangjaelee)    📒 [http://www.awx.kr](http://www.awx.kr)

---

&nbsp;

## Overview

프로메테우스를 설치하는 방법으로는 다양한 방법이 존재하며 다음과 같습니다.

- [Prometheus Community Helm Charts](https://github.com/prometheus-community/helm-charts)
- [Prometheus Operator](https://github.com/prometheus-operator/prometheus-operator)
- [kube-prometheus](https://github.com/prometheus-operator/kube-prometheus)

이 글에서는 Prometheus Community Helm Charts를 사용하여 쿠버네티스에 설치하는 방법을 알아봅니다.

&nbsp;

## Prerequisites

- [kubectl](https://kubernetes.io/docs/tasks/tools/install-kubectl/) command-line tool
- [helm](https://helm.sh/) command-line tool
- [Persistent Volume](https://kubernetes.io/ko/docs/concepts/storage/persistent-volumes/)
- [External Load Balancer](https://kubernetes.io/docs/tasks/access-application-cluster/create-external-load-balancer/)

&nbsp;

## Step 1. Prometheus Install

### Step 1.1. Add a Repo Info

Prometheus Community Helm Charts를 등록 합니다.

```bash
$ helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
$ helm repo update
```

chart에서는 다음과 같이 다양한 프로그램의 설치를 지원합니다.

```bash
$ helm search repo prometheus-community
NAME                                              	CHART VERSION	APP VERSION	DESCRIPTION
prometheus-community/alertmanager                 	0.18.1       	v0.23.0    	The Alertmanager handles alerts sent by client ...
prometheus-community/kube-prometheus-stack        	35.5.1       	0.56.3     	kube-prometheus-stack collects Kubernetes manif...
prometheus-community/kube-state-metrics           	4.8.1        	2.5.0      	Install kube-state-metrics to generate and expo...
prometheus-community/prometheus                   	15.9.2       	2.34.0     	Prometheus is a monitoring system and time seri...
prometheus-community/prometheus-adapter           	3.3.1        	v0.9.1     	A Helm chart for k8s prometheus adapter
prometheus-community/prometheus-blackbox-exporter 	5.8.1        	0.20.0     	Prometheus Blackbox Exporter
prometheus-community/prometheus-cloudwatch-expo...	0.19.0       	0.14.0     	A Helm chart for prometheus cloudwatch-exporter
prometheus-community/prometheus-conntrack-stats...	0.1.0        	0.2.2      	A Helm chart for conntrack-stats-exporter
prometheus-community/prometheus-consul-exporter   	0.5.0        	0.4.0      	A Helm chart for the Prometheus Consul Exporter
prometheus-community/prometheus-couchdb-exporter  	0.2.0        	1.0        	A Helm chart to export the metrics from couchdb...
prometheus-community/prometheus-druid-exporter    	0.11.0       	v0.8.0     	Druid exporter to monitor druid metrics with Pr...
prometheus-community/prometheus-elasticsearch-e...	4.12.0       	1.3.0      	Elasticsearch stats exporter for Prometheus
prometheus-community/prometheus-json-exporter     	0.2.1        	v0.3.0     	Install prometheus-json-exporter
prometheus-community/prometheus-kafka-exporter    	1.5.0        	v1.4.1     	A Helm chart to export the metrics from Kafka i...
prometheus-community/prometheus-mongodb-exporter  	2.10.0       	v0.11.0    	A Prometheus exporter for MongoDB metrics
prometheus-community/prometheus-mysql-exporter    	1.8.1        	v0.14.0    	A Helm chart for prometheus mysql exporter with...
prometheus-community/prometheus-nats-exporter     	2.9.3        	0.9.3      	A Helm chart for prometheus-nats-exporter
prometheus-community/prometheus-node-exporter     	3.3.0        	1.3.1      	A Helm chart for prometheus node-exporter
prometheus-community/prometheus-operator          	9.3.2        	0.38.1     	DEPRECATED - This chart will be renamed. See ht...
prometheus-community/prometheus-pingdom-exporter  	2.4.1        	20190610-1 	A Helm chart for Prometheus Pingdom Exporter
prometheus-community/prometheus-postgres-exporter 	3.0.0        	0.10.1     	A Helm chart for prometheus postgres-exporter
prometheus-community/prometheus-pushgateway       	1.18.1       	1.4.2      	A Helm chart for prometheus pushgateway
prometheus-community/prometheus-rabbitmq-exporter 	1.2.0        	v0.29.0    	Rabbitmq metrics exporter for prometheus
prometheus-community/prometheus-redis-exporter    	4.7.0        	1.27.0     	Prometheus exporter for Redis metrics
prometheus-community/prometheus-snmp-exporter     	1.1.0        	0.19.0     	Prometheus SNMP Exporter
prometheus-community/prometheus-stackdriver-exp...	2.2.0        	0.12.0     	Stackdriver exporter for Prometheus
prometheus-community/prometheus-statsd-exporter   	0.4.2        	0.22.1     	A Helm chart for prometheus stats-exporter
prometheus-community/prometheus-to-sd             	0.4.0        	0.5.2      	Scrape metrics stored in prometheus format and ...
```

### Step 1.2. Installing kube-state-metrics

프로메테우스를 설치하기에 앞서 쿠버네티스 API로 부터 쿠버네티스 클러스터 내 Object (deployemtns, pods, jobs, cronjobs 등 외)에 대한 지표를 생성하기 위해 kube-state-metrics [[링크]](https://github.com/kubernetes/kube-state-metrics)을 설치 합니다.

설치시 kube-system 네임스페이스 사용을 권장합니다.

```bash
$ helm install kube-state-metrics prometheus-community/kube-state-metrics -n kube-system
NAME: kube-state-metrics
LAST DEPLOYED: Wed Jun  8 11:09:03 2022
NAMESPACE: kube-system
STATUS: deployed
REVISION: 1
TEST SUITE: None
NOTES:
kube-state-metrics is a simple service that listens to the Kubernetes API server and generates metrics about the state of the objects.
The exposed metrics can be found here:
https://github.com/kubernetes/kube-state-metrics/blob/master/docs/README.md#exposed-metrics

The metrics are exported on the HTTP endpoint /metrics on the listening port.
In your case, kube-state-metrics.kube-system.svc.cluster.local:8080/metrics

They are served either as plaintext or protobuf depending on the Accept header.
They are designed to be consumed either by Prometheus itself or by a scraper that is compatible with scraping a Prometheus client endpoint.
```

```bash
$ kubectl get pod,svc,deploy,replicaset -n kube-system | egrep 'NAME|kube-state-metrics'
NAME                                           READY   STATUS    RESTARTS          AGE
pod/kube-state-metrics-77f54c6d8b-j9jrc        1/1     Running   1 (4h31m ago)     5h49m

NAME                         TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)                  AGE
service/kube-state-metrics   ClusterIP   10.96.62.193    <none>        8080/TCP                 5h49m

NAME                                      READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/kube-state-metrics        1/1     1            1           5h49m

NAME                                                 DESIRED   CURRENT   READY   AGE
replicaset.apps/kube-state-metrics-77f54c6d8b        1         1         1       5h49m
```

### Step 1.3. Deploy Prometheus using Helm

배포하기에 앞서 프로메테우스 설정을 환경에 맞게 변경하기 위해 helm values를 YAML 파일로 추출하고 수정 합니다.

```bash
$ helm show values prometheus-community/prometheus > prometheus-values.yaml
```

Helm을 사용하여 프로메테우스를 배포 합니다.

```bash
$ helm install prometheus prometheus-community/prometheus -n prometheus --create-namespace  -f prometheus-values.yaml
NAME: prometheus
LAST DEPLOYED: Wed Jun  8 14:41:45 2022
NAMESPACE: prometheus
STATUS: deployed
REVISION: 1
TEST SUITE: None
NOTES:
The Prometheus server can be accessed via port 80 on the following DNS name from within your cluster:
prometheus-server.prometheus.svc.cluster.local

Get the Prometheus server URL by running these commands in the same shell:
  export POD_NAME=$(kubectl get pods --namespace prometheus -l "app=prometheus,component=server" -o jsonpath="{.items[0].metadata.name}")
  kubectl --namespace prometheus port-forward $POD_NAME 9090

The Prometheus alertmanager can be accessed via port 80 on the following DNS name from within your cluster:
prometheus-alertmanager.prometheus.svc.cluster.local

Get the Alertmanager URL by running these commands in the same shell:
  export POD_NAME=$(kubectl get pods --namespace prometheus -l "app=prometheus,component=alertmanager" -o jsonpath="{.items[0].metadata.name}")
  kubectl --namespace prometheus port-forward $POD_NAME 9093
#################################################################################
######   WARNING: Pod Security Policy has been moved to a global property.  #####
######            use .Values.podSecurityPolicy.enabled with pod-based      #####
######            annotations                                               #####
######            (e.g. .Values.nodeExporter.podSecurityPolicy.annotations) #####
#################################################################################

The Prometheus PushGateway can be accessed via port 9091 on the following DNS name from within your cluster:
prometheus-pushgateway.prometheus.svc.cluster.local

Get the PushGateway URL by running these commands in the same shell:
  export POD_NAME=$(kubectl get pods --namespace prometheus -l "app=prometheus,component=pushgateway" -o jsonpath="{.items[0].metadata.name}")
  kubectl --namespace prometheus port-forward $POD_NAME 9091

For more information on running Prometheus, visit:
https://prometheus.io/
```

배포가 잘 되었는 확인해 볼까요?

```bash
$ kubectl get all,ing,pv,pvc -n prometheus
NAME                                                READY   STATUS    RESTARTS   AGE
pod/prometheus-alertmanager-6576f6f497-zcfw8        2/2     Running   0          70s
pod/prometheus-kube-state-metrics-748fc7f64-lgv55   1/1     Running   0          70s
pod/prometheus-node-exporter-67862                  1/1     Running   0          70s
pod/prometheus-node-exporter-9flnx                  1/1     Running   0          70s
pod/prometheus-node-exporter-rkntr                  1/1     Running   0          70s
pod/prometheus-pushgateway-6475d4bbcc-j7s2q         1/1     Running   0          70s
pod/prometheus-server-6db9756558-n9mqf              2/2     Running   0          70s

NAME                                    TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)    AGE
service/prometheus-alertmanager         ClusterIP   10.108.116.101   <none>        80/TCP     70s
service/prometheus-kube-state-metrics   ClusterIP   10.96.215.1      <none>        8080/TCP   70s
service/prometheus-node-exporter        ClusterIP   10.105.200.171   <none>        9100/TCP   70s
service/prometheus-pushgateway          ClusterIP   10.99.102.117    <none>        9091/TCP   70s
service/prometheus-server               ClusterIP   10.96.69.204     <none>        80/TCP     70s

NAME                                      DESIRED   CURRENT   READY   UP-TO-DATE   AVAILABLE   NODE SELECTOR   AGE
daemonset.apps/prometheus-node-exporter   3         3         3       3            3           <none>          70s

NAME                                            READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/prometheus-alertmanager         1/1     1            1           70s
deployment.apps/prometheus-kube-state-metrics   1/1     1            1           70s
deployment.apps/prometheus-pushgateway          1/1     1            1           70s
deployment.apps/prometheus-server               1/1     1            1           70s

NAME                                                      DESIRED   CURRENT   READY   AGE
replicaset.apps/prometheus-alertmanager-6576f6f497        1         1         1       70s
replicaset.apps/prometheus-kube-state-metrics-748fc7f64   1         1         1       70s
replicaset.apps/prometheus-pushgateway-6475d4bbcc         1         1         1       70s
replicaset.apps/prometheus-server-6db9756558              1         1         1       70s

NAME                                                CLASS   HOSTS                 ADDRESS         PORTS     AGE
ingress.networking.k8s.io/prometheus-alertmanager   nginx   alertmanager.awx.kr   192.168.1.181   80, 443   70s
ingress.networking.k8s.io/prometheus-pushgateway    nginx   pushgateway.awx.kr    192.168.1.181   80, 443   70s
ingress.networking.k8s.io/prometheus-server         nginx   prometheus.awx.kr     192.168.1.181   80, 443   70s

NAME                                                        CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS   CLAIM                                 STORAGECLASS   REASON   AGE
persistentvolume/pvc-12723a0b-4963-40a3-b0c7-74f8ea0daf24   8Gi        RWO            Delete           Bound    prometheus/prometheus-alertmanager    nfs-client              70s
persistentvolume/pvc-b9912e38-fd6d-49a3-a44b-72c4fbd20b8f   8Gi        RWO            Delete           Bound    prometheus/prometheus-server          nfs-client              70s

NAME                                            STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   AGE
persistentvolumeclaim/prometheus-alertmanager   Bound    pvc-12723a0b-4963-40a3-b0c7-74f8ea0daf24   8Gi        RWO            nfs-client     70s
persistentvolumeclaim/prometheus-server         Bound    pvc-b9912e38-fd6d-49a3-a44b-72c4fbd20b8f   8Gi        RWO            nfs-client     70s
```

프로메테우스 서버와 alertmanager는 컨테이너가 종료 되더라고 수집하던 지표 데이터를 보존하기 위해 Persistent Volume(PV)를 사용 합니다. 이렇게 하면 컨테이너가 종료 되어도 PV에 데이터가 저장되어 있어 삭제 되지 않고 새로 생성된 컨테이너에서 지속적으로 데이터를 사용할 수 있기 때문 입니다.

&nbsp;

## Step 2. Connect to UI

### Step 2.1. Expose a Dashboard

service/prometheus-server와  service/prometheus-alertmanager의 `spec.type`을 변경하여 쿠버네티스 클러스터 외부에서 접속할 수 있게 변경합니다.

필자는 External Load Balancer로 MetalLB를 사용하고 있어 type으로 LoadBalancer를 사용했지만 External Load Balancer의 사용이 어려운 환경이라면 NodePort로 사용하셔도 됩니다.

```bash
$ kubectl patch svc prometheus-server -n prometheus -p '{"spec":{"type":"LoadBalancer"}}'
$ kubectl patch svc prometheus-alertmanager -n prometheus -p '{"spec":{"type":"LoadBalancer"}}'

$ export PROMETHEUS_IP=$(kubectl get svc/prometheus-server -n prometheus -o=jsonpath='{.status.loadBalancer.ingress[0].ip}')
$ export ALERTMANAGER_IP=$(kubectl get svc/prometheus-alertmanager -n prometheus -o=jsonpath='{.status.loadBalancer.ingress[0].ip}')

$ export PROMETHEUS_PORT=$(kubectl get svc/prometheus-server -n prometheus -o=jsonpath='{.spec.ports[0].port}')
$ export ALERTMANAGER_PORT=$(kubectl get svc/prometheus-alertmanager -n prometheus -o=jsonpath='{.spec.ports[0].port}')

$ echo -e "prometheus : $PROMETHEUS_IP:$PROMETHEUS_PORT\nalertmanager : $ALERTMANAGER_IP:$ALERTMANAGER_PORT"
prometheus : 192.168.1.182:80
alertmanager : 192.168.1.183:80
```

프로메테우스 서버와 alertmanager의 UI로 제공되는 IP Address는 각각 192.1681.182, 192.168.1.183 임을 알 수 있습니다.

### Step 2.2. Connect to UI

앞서 알아낸 프로메테우스 서버와 alertmanager UI의 IP를 가지고 웹 브라우저를 사용하여 UI에 접속 합니다.

- **프로메테우스 서버**
    
    ![Prometheus_UI_01.png](https://raw.githubusercontent.com/jangjaelee/tutorials-prometheus/main/img/Prometheus_UI_01.png)
    
    ![Prometheus_UI_02.png](https://raw.githubusercontent.com/jangjaelee/tutorials-prometheus/main/img/Prometheus_UI_02.png)
    

- **Alertmanager**
    
    ![Alertmanager_UI_01.png](https://raw.githubusercontent.com/jangjaelee/tutorials-prometheus/main/img/Alertmanager_UI_01.png)
    

이상으로 Prometheus Community Helm Charts를 사용한 프로메테우스 설치 방법을 알아 보았습니다.

&nbsp;

# Official Website

**Website**

- Prometheus
    - [https://prometheus.io/](https://prometheus.io/)
- Alertmanager
    - [https://prometheus.io/docs/alerting/latest/alertmanager/](https://prometheus.io/docs/alerting/latest/alertmanager/)

**GitHub**

- Prometheus
    - [https://github.com/prometheus/prometheus](https://github.com/prometheus/prometheus)
- Prometheus Community
    - [https://github.com/prometheus-community](https://github.com/prometheus-community)
    - Helm Charts
        - [https://github.com/prometheus-community/helm-charts](https://github.com/prometheus-community/helm-charts)
- Alertmanager
    - [https://github.com/prometheus/alertmanager](https://github.com/prometheus/alertmanager)

**Artifact Hub**

- Prometheus
    - [https://artifacthub.io/packages/helm/prometheus-community/prometheus](https://artifacthub.io/packages/helm/prometheus-community/prometheus)
- Alertmanager
    - [https://artifacthub.io/packages/helm/prometheus-community/alertmanager](https://artifacthub.io/packages/helm/prometheus-community/alertmanager)

&nbsp;

# Reference

- [https://medium.com/finda-tech/prometheus란-cf52c9a8785f](https://medium.com/finda-tech/prometheus%EB%9E%80-cf52c9a8785f)
- [https://devopscube.com/setup-prometheus-monitoring-on-kubernetes/](https://devopscube.com/setup-prometheus-monitoring-on-kubernetes/)
- [https://ikcoo.tistory.com/107](https://ikcoo.tistory.com/107)
- [https://velog.io/@pingping95/Kubernetes-Prometheus-Grafana-모니터링-설치-KVM](https://velog.io/@pingping95/Kubernetes-Prometheus-Grafana-%EB%AA%A8%EB%8B%88%ED%84%B0%EB%A7%81-%EC%84%A4%EC%B9%98-KVM)
- [https://joobly.tistory.com/58](https://joobly.tistory.com/58)
- [https://kangwoo.kr/2020/06/13/kubernetes-monitoring-1-kube-prometheus-설치하기/](https://kangwoo.kr/2020/06/13/kubernetes-monitoring-1-kube-prometheus-%EC%84%A4%EC%B9%98%ED%95%98%EA%B8%B0/)

&nbsp;

##

**END**