# SonarQube Community Edition Helm Chart

이 차트는 [SonarQube Community Edition](https://www.sonarqube.org/)을 Kubernetes 클러스터에 배포하기 위한 Helm Chart입니다.
공식 [sonarqube](https://github.com/SonarSource/helm-chart-sonarqube) 차트를 기반으로 하며, 사용 편의성을 위해 기본 설정을 튜닝하였습니다.

## 주요 기능
- SonarQube Community Edition 자동 선택
- Ingress 및 Service(NodePort/ClusterIP) 간편 설정
- 내장 PostgreSQL 지원 및 외부 DB 연결 옵션 제공

## 설치 방법

### 1. 차트 준비
```bash
# 차트 의존성 업데이트
helm dependency update
```

### 2. 배포 (기본 설정)
기본적으로 `ClusterIP` 타입의 서비스와 내장 PostgreSQL이 배포됩니다.
```bash
helm install sonarqube . \
  --namespace sonarqube \
  --create-namespace
```

### 3. 배포 (NodePort 사용)
외부 로드밸런서 없이 바로 접속하고 싶은 경우 NodePort를 사용할 수 있습니다.
```bash
helm install sonarqube . \
  --namespace sonarqube \
  --create-namespace \
  --set sonarqube.service.type=NodePort \
  --set sonarqube.service.nodePort=31160
```
배포 후 `http://<NodeIP>:31160`으로 접속 가능합니다. (기본 계정: `admin` / `admin`)

### 4. 배포 (Ingress 사용)
Ingress Controller가 설치된 환경에서 도메인으로 접속하려면 Ingress를 활성화하세요.
`values.yaml`에서 `sonarqube.ingress` 설정을 수정하거나 아래와 같이 실행합니다.

```bash
helm install sonarqube . \
  --namespace sonarqube \
  --create-namespace \
  --set sonarqube.ingress.enabled=true \
  --set sonarqube.ingress.hosts[0].name=sonarqube.example.com \
  --set sonarqube.ingress.hosts[0].path=/
```

## Persistent Volume Configuration

이 차트는 SonarQube 데이터 영속성을 위해 로컬 `PersistentVolume` (PV) 및 `PersistentVolumeClaim` (PVC)을 포함하고 있습니다.

- **PV 파일**: `templates/pv.yaml`
- **PVC 파일**: `templates/pvc.yaml`

배포 시 자동으로 생성되지만, 수동으로 확인하거나 적용해야 할 경우 다음 명령어를 사용하십시오:

```bash
# PV 및 PVC 상태 확인
kubectl get pv sonarqube-pv
kubectl get pvc sonarqube-pvc
```

데이터는 기본적으로 노드의 `/data/sonarqube-data` 경로에 저장됩니다 (`hostPath`).

## 설정 값 (Values)

| Parameter | Description | Default |
|-----------|-------------|---------|
| `sonarqube.community.enabled` | Community Edition 활성화 여부 | `true` |
| `sonarqube.edition` | 에디션 명시 (Community 사용 시 비워둠) | `""` |
| `sonarqube.service.type` | Service 타입 (ClusterIP, NodePort, LoadBalancer) | `ClusterIP` |
| `sonarqube.ingress.enabled` | Ingress 활성화 여부 | `false` |
| `sonarqube.postgresql.enabled` | 내장 PostgreSQL 사용 여부 | `true` |
| `sonarqube.persistence.enabled` | PV 사용 여부 | `true` |

더 자세한 설정은 `values.yaml` 파일 및 공식 [SonarQube Chart 문서](https://github.com/SonarSource/helm-chart-sonarqube)를 참고하세요.
