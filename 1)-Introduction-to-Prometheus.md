---

2021.10. 이장재    📧 cine0831@gmail.com     📂 [https://github.com/jangjaelee](https://github.com/jangjaelee)    📒 [http://www.awx.kr](http://www.awx.kr)

---

&nbsp;

# Overview

## What is Prometheus?

Prometheus는 2012년 SoundCloud社에서  개발한 오픈소스 시스템 모니터링 및 alerting toolkit 이며, CNCF에 소속된 오픈소스 프로젝트로 Kubernetes 클러스터 및 Docker 컨테이너들을 손쉽게 모니터링이 가능 합니다.

주로 CPU, 메모리 사용량 등의 메트릭 데이터에 대한 Application Performance Monitoring(APM) 구축을 목적으로 사용됩니다.

Pormetheus는 메트릭을 시계열 데이터(time series)로 수집하고 저장하며 메트릭 정보는 레이블(label)이라는 선택적 key/value 쌍, 기록된 타임스탬프와 함께 저장 됩니다.

&nbsp;

## Features

다음은 Prometheus의 주요 기능 입니다.

- 메트릭 이름 및 key/value pairs로 식별되는 시계열 데이터가 있는 다차원 [데이터 모델](https://prometheus.io/docs/concepts/data_model/)
- 다차원 데이터 모델을 활용하는 [유연한 쿼리 언어, PromQL](https://prometheus.io/docs/prometheus/latest/querying/basics/)
- 분산 스토리지에 대해 의존성 없으며, 단일 서버 노드들은 자율성을 제공
- 시계열(time series) 데이터 수집은 HTTP(Rest)를 통해 Pull 기반으로 수집
- [Push 기반](https://prometheus.io/docs/instrumenting/pushing/)도 지원하며 중개 게이트웨이를 통해 시계열(time series) 데이터 수집
- 모니터링 대상은 정적 구성(YAML) 또는 Service Discovery를 통해 발견(Discovery)
- 다중 모드의 그래프와 대시보드 지원

&nbsp;

## Concepts

- 데이터 모델(Data model)
- 메트릭 유형(Metric types)
- 작업 및 인스턴스(Jos and instances)

&nbsp;

## Architecture

대부분의 모니터링 도구들은 각 서버에 agent를 설치하고 agent가 메트릭 데이터들을 수집해서 서버로 보내는 Push 방식을 취하고 있으지만 Prometheus는 Pull 방식을 사용하여 서버에 agent가 구동되어 있으면 주시적으로 agent로 부터 데이터를 가져오는 방식을 취합니다. 

Prometheus의 아키텍처는 다음과 같습니다.

![Prometheus_architecture.png](https://raw.githubusercontent.com/jangjaelee/tutorials-prometheus/main/img/Prometheus_architecture.png)

&nbsp;

## Components

Prometheus는 다음의 구성 요소로 구성 되어 있습니다.

- [Prometheus server](https://prometheus.io/docs/introduction/overview/)
    - 주기적으로 수집한 데이터를 저장하는 역할는 하는 핵심 구성 요소 이며, 세 가지 구성 요소로 구성되어 있습니다.
        - Retrival
            - 애플리케이션 endpoint로부터 데이터를 검색(retrieve) 하는데 도움을 제공
        - TSDB(Time Series Database)
            - 데이터를 검색 및 분석할 수 있는 메트릭 데이터를 저장하는 시계열 데이터베이스
        - HTTP Server
            - 시각화 목적으로 수집된 데이터를 대시보드에 푸시하는 PromQL 언어 허용
- [Service discovery](https://prometheus.io/docs/guides/file-sd/)
    - 프로메테우스는 주기적으로 대상 시스템의 Exporter로 부터 메트릭을 수집할 때 Pulling 방식을 사용하는데 Autoscaling 등으로 대상 시스템이 가변적으로 변경될 경우 모니터링 대상의 IP 주소들을 알수 없는 어려운 점이 있다.
    - 이러한 문제를 해결하기 위한 방안으로 프로메테우스는 서비스 디스커버리 시스템과 통합 하도록 되어 있으며, 대상에 대한 IP 또는 기타 접속 정보를 설정파일로 정의하여 모니터링 정보를 가져오는 방식을 사용합니다.
    - [Kubernetes](https://prometheus.io/docs/prometheus/latest/configuration/configuration/#kubernetes_sd_config), [Consul](https://prometheus.io/docs/prometheus/latest/configuration/configuration/#consul_sd_config), [AWS EC2](https://prometheus.io/docs/prometheus/latest/configuration/configuration/#ec2_sd_config), [Azure VM](https://prometheus.io/docs/prometheus/latest/configuration/configuration/#azure_sd_config) 등을 포함하여 스크랩 대상을 검색하기 위한 다양한 [서비스 검색 옵션](https://github.com/prometheus/prometheus/tree/main/discovery)을 제공 합니다.
- [Pushgateway](https://prometheus.io/docs/practices/pushing/#when-to-use-the-pushgateway)
    - Pulling 방식으로 스크랩(접근)할 수 없는 곳에 데이터가 존재하는 경우 Proxy Forwarding을 해서 메트릭을 Push 할 수 있는 중개 서비스 입니다.
    - 쉽게 이야기 하면 application이 Pushgateway에 메트릭을 Push 하면, Prometheus Server가 Pushgateway에 접근해 메트릭을 Pulling 하는 방식 입니다.
    - 주로 Exporter와 같은 컴포넌트로 수집하기 어려운 [batch jobs](https://prometheus.io/docs/practices/instrumentation/#batch-jobs)을 사용하여 데이터 등을 수집할 때 사용됩니다.
- [Client Library](https://prometheus.io/docs/instrumenting/clientlibs/)
    - 서비스를 모니터링 하기위해 Client Library 중 하나를 통해 코드를 계측하고 메트릭 유형을 구현하는데 사용 됩니다.
    - 공식적으로 일부 언어 (Go, Java or Scla, Python, Ruby)를 지원하며, 비공식적으로는 Bash, C, PHP, Node.js, Etc... 등을 지원 합니다.
- [Exporter](https://prometheus.io/docs/instrumenting/exporters/)
    - 다양한 서비스/시스템의 메트릭을 수집하는데 사용되는 agent와 같다고 보시면 됩니다.
    - 예를 들어 인스턴스(노드)의 CPU, Memory 등의 메트릭 정보를 수집할 때 사용 하는 [Node exporter](https://github.com/prometheus/node_exporter), MySQL Database의 메트릭을 수집 할 때 사용하는 [mysqld exporter](https://github.com/prometheus/mysqld_exporter) 등 이외에 다양한 custom exporter 들이 오픈소스로 개발되어 사용할 수 있으며, Prometheus는 exporter에서 제공되는 metric을 스크랩 해갈 수 있습니다.
- [Alertmanager](https://prometheus.io/docs/alerting/latest/alertmanager/)
    - 임계치를 설정하여 특정 메트릭이 임계치를 넘기거나 경계에 걸렸을때 Email, Slack, pagerduty, HTTP Webhook 등을 통해 알림을 보낼 수 있습니다.
    - 또한, [UI 기능(Expression Browser)](https://prometheus.io/docs/alerting/latest/alertmanager/)을 내장하고 있어 데이터를 시각화 할 수도 있지만 내장된 기능이 미약하여 보통은 Grafana를 연동후 다양하게 제공되는 시각화 플러그인을 사용하여 대시보드를 꾸밀 수 있습니다.
- [Data visualization](https://prometheus.io/docs/visualization/grafana/)
    - 프로메테우스의 메트릭 데이터를 시각화 하는 도구를 제공하는 역할을 하며, Alertmanager에서 언급 하였듯이 자체 내장 UI기능이 미약하기 때문에 Grafana를 사용하여 대시보드를 다양하게 제작 할 수 있습니다.
    - Grafana는 2.5.0(2015-10-28)부터 데이터 소스로 Prometheus를 지원하여 PromQL를 사용하여 개발자가 원하는 커스텀 대시보드를 제작 할 수 있습니다.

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
- Alertmanager
    - [https://github.com/prometheus/alertmanager](https://github.com/prometheus/alertmanager)

**Artifact Hub**

- Prometheus
    - [https://artifacthub.io/packages/helm/prometheus-community/prometheus](https://artifacthub.io/packages/helm/prometheus-community/prometheus)
- Alertmanager
    - [https://artifacthub.io/packages/helm/prometheus-community/alertmanager](https://artifacthub.io/packages/helm/prometheus-community/alertmanager)

&nbsp;

## References

- [https://devopscube.com/setup-prometheus-monitoring-on-kubernetes/](https://devopscube.com/setup-prometheus-monitoring-on-kubernetes/)
- Prometheus Definitive Guide
    - Part I - [Metrics and Use Cases](https://www.infracloud.io/blogs/prometheus-architecture-metrics-use-cases/)
    - Part II - [Prometheus Query Language(PromQL)](https://www.infracloud.io/blogs/promql-prometheus-guide/)
    - Part III - [Prometheus Operator](https://www.infracloud.io/blogs/prometheus-operator-helm-guide/)

&nbsp;

##

**END**