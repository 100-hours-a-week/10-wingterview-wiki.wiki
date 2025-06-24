<h2>목차</h2>
<ul>
  <li><a href="#1-클러스터-아키텍처-설계">1. 클러스터 아키텍처 설계</a></li>
  <li><a href="#2-kubeadm-배포-도입-배경">2. kubeadm 배포 도입 배경</a></li>
  <li><a href="#3-오케스트레이션-전략-및-자동화">3. 오케스트레이션 전략 및 자동화</a></li>
  <li><a href="#4-배포-프로세스-설계">4. 배포 프로세스 설계</a></li>
  <li><a href="#5-이미지-및-helm-chart-구조">5. 이미지 및 Helm Chart 구조</a></li>
  <li><a href="#6-네트워크-모니터링-및-로깅-전략">6. 네트워크, 모니터링 및 로깅 전략</a></li>
</ul>

<h1>1. 클러스터 아키텍처 설계</h1>

<h2>1.1. EC2 인스턴스 사양 및 비용</h2>
<img width="593" alt="Image" src="https://github.com/user-attachments/assets/192d8655-2727-406f-bc05-4d996eb0645a" />
<img width="619" alt="Image" src="https://github.com/user-attachments/assets/95263311-7005-4aeb-a21f-3244bf919cb1" />
<p>클러스터는 다음과 같은 역할별 EC2 인스턴스로 구성된다. 비용 효율성과 워크로드 분산을 고려하여, 서비스 유형에 따라 노드를 분리하였다.</p>

<table>
  <thead>
    <tr>
      <th>역할</th>
      <th>인스턴스 타입</th>
      <th>개수</th>
      <th>설명</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Control Plane</td>
      <td>t3.medium</td>
      <td>1</td>
      <td>API server, etcd, scheduler, controller-manager 등 실행</td>
    </tr>
    <tr>
      <td>Worker - Frontend/Backend/AI</td>
      <td>t3.small</td>
      <td>3</td>
      <td>각각 frontend, backend, AI 서비스 전용 pod 배치</td>
    </tr>
    <tr>
      <td>Worker - DB</td>
      <td>t3.medium</td>
      <td>1</td>
      <td>DB pod 및 PVC 실행, 안정성을 고려한 별도 노드 구성</td>
    </tr>
    <tr>
      <td>Worker - DevOps</td>
      <td>t2.micro</td>
      <td>1</td>
      <td>Jenkins, ArgoCD 등 경량 DevOps 서비스 전용</td>
    </tr>
    <tr>
      <td>Worker - Monitoring</td>
      <td>t3.small</td>
      <td>1</td>
      <td>Prometheus, Grafana, Loki 등 관측 도구 실행</td>
    </tr>
  </tbody>
</table>

<p>- 전체 노드는 <code>kubelet</code> 및 <code>kube-proxy</code>를 기본적으로 포함하며, 내부 네트워크는 <code>Calico CNI</code>로 구성된다.</p>

<h2>1.2. 노드 구성 및 역할 분담</h2>

<p>전체 클러스터는 아래와 같은 <strong>역할 기반 노드 분리</strong> 원칙에 따라 설계되었다:</p>

<ul>
  <li><strong>Control-plane 노드</strong>
    <ul>
      <li><code>taint</code> 설정을 통해 워크로드 배치를 제한하고 클러스터 제어 전용으로 운영</li>
    </ul>
  </li>
  <li><strong>서비스 전용 워커 노드</strong>
    <ul>
      <li><code>nodeSelector</code>, <code>affinity</code>를 활용하여 pod가 해당 서비스 전용 노드에만 배치되도록 구성</li>
      <li>AI 서버의 경우 향후 GPU 노드 확장을 고려해 label 기반 구성 설계 예정</li>
    </ul>
  </li>
  <li><strong>DevOps/Monitoring 노드</strong>
    <ul>
      <li>부하가 낮은 Jenkins, ArgoCD, Prometheus, Grafana 등을 경량 노드에 분산 배치</li>
    </ul>
  </li>
</ul>

<hr />

<h2>1.3. 서비스별 워크로드 분석 및 Pod 수 산정</h2>

<p>서비스의 동시 요청 처리량, 리소스 요구량, 고가용성(HA) 요구 여부 등을 고려하여 초기 pod 수를 산정하였다.</p>

<table>
  <thead>
    <tr>
      <th>네임스페이스</th>
      <th>주요 서비스</th>
      <th>예상 Pod 수</th>
      <th>산정 근거</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>frontend</code></td>
      <td>React + Nginx</td>
      <td>1</td>
      <td>정적 파일 서빙, S3/CloudFront로 이전 가능</td>
    </tr>
    <tr>
      <td><code>backend</code></td>
      <td>Spring Boot API</td>
      <td>2</td>
      <td>2 Pod 이상으로 HA 보장 및 ALB 라우팅</td>
    </tr>
    <tr>
      <td><code>ai</code></td>
      <td>FastAPI + vLLM</td>
      <td>3</td>
      <td>모델 응답 시간, 비동기 처리 고려</td>
    </tr>
    <tr>
      <td><code>db</code></td>
      <td>MySQL 또는 ChromaDB</td>
      <td>1</td>
      <td>PersistentVolume 기반 단일 Pod (Stateful)</td>
    </tr>
    <tr>
      <td><code>devops</code></td>
      <td>Jenkins, ArgoCD</td>
      <td>2</td>
      <td>빌드/배포 프로세스 병렬 실행 고려</td>
    </tr>
    <tr>
      <td><code>monitoring</code></td>
      <td>Prometheus, Grafana, Loki</td>
      <td>3</td>
      <td>Exporter, Dashboard, Log 수집기 분리 배치</td>
    </tr>
  </tbody>
</table>

<p>- Pod 수는 향후 HPA(HorizontalPodAutoscaler)를 도입할 수 있도록 설계</p>

<hr />

<h2>1.4. 클러스터 구성 요약</h2>

<ul>
  <li>총 노드 수: 7 (control-plane 1 + worker 6)</li>
  <li>총 예상 pod 수: 초기 기준 약 10개 이상</li>
  <li>서비스별 네임스페이스 구분으로 관리/보안/모니터링 측면에서 격리 구조 확보</li>
  <li>배포 도구(Helm, ArgoCD) 및 관측 도구(Prometheus, Grafana, Loki) 포함</li>
</ul>
<hr />

<h1>2. kubeadm 배포 도입 배경</h1>

<h2>2.1. kubeadm 정의</h2>

<p>kubeadm은 Kubernetes 클러스터를 직접 설치하고 구성하기 위한 공식 툴킷으로, <code>kubeadm init</code>, <code>kubeadm join</code> 명령을 통해 control-plane 및 worker 노드를 효율적으로 구성할 수 있다.</p>

<ul>
  <li>Kubernetes 프로젝트에서 공식적으로 제공하는 경량 설치 도구</li>
  <li>복잡한 내부 구성 없이 표준 절차에 따라 안정적으로 클러스터 부트스트랩 수행</li>
  <li>TLS 인증서, etcd 구성, 네트워킹 초기화 등을 자동화하여 운영환경 구축을 단순화</li>
</ul>

<hr />

<h2>2.2. 배포 방식 비교 및 kubeadm 선택 이유</h2>

<table>
  <thead>
    <tr>
      <th>항목</th>
      <th>Docker 기반 단일 배포</th>
      <th>Minikube</th>
      <th>kubeadm <strong>(선택)</strong></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>용도</strong></td>
      <td>단일 서버 간단 배포</td>
      <td>로컬 개발/테스트 전용</td>
      <td>실서비스 수준 클러스터 구축 및 운영</td>
    </tr>
    <tr>
      <td><strong>구성 방식</strong></td>
      <td>단일 EC2 + Docker Compose</td>
      <td>단일 노드 VM (로컬 실행)</td>
      <td>Control-plane + Worker 노드 분리, 멀티 노드 구성</td>
    </tr>
    <tr>
      <td><strong>확장성</strong></td>
      <td>수동 컨테이너 관리</td>
      <td>노드 확장 불가</td>
      <td>노드 수평 확장 및 HPA 구성 가능</td>
    </tr>
    <tr>
      <td><strong>무중단 배포</strong></td>
      <td>불가능, 전체 재시작 발생</td>
      <td>미지원</td>
      <td>Rolling Update, Canary 배포 전략 구성 가능</td>
    </tr>
    <tr>
      <td><strong>자동화 연계</strong></td>
      <td>Jenkins + SSH 실행 기반</td>
      <td>제한적</td>
      <td>Helm, ArgoCD 등 GitOps 기반 자동화 연계 우수</td>
    </tr>
    <tr>
      <td><strong>서비스 격리</strong></td>
      <td>불가, 의존성 높음</td>
      <td>불가</td>
      <td>네임스페이스 및 taint/toleration 기반 자원 분리</td>
    </tr>
    <tr>
      <td><strong>모니터링 구성</strong></td>
      <td>Prometheus 수동 구성</td>
      <td>미지원 또는 제한적</td>
      <td>Prometheus, Grafana, Loki 등 클러스터 전용 구성 가능</td>
    </tr>
    <tr>
      <td><strong>운영 적합성</strong></td>
      <td>장애 대응 및 롤백 어려움</td>
      <td>실운영 불가</td>
      <td>운영 서비스 구성 제어, 자가 복구 및 확장 유리</td>
    </tr>
    <tr>
      <td><strong>구성 자유도</strong></td>
      <td>Dockerfile/Compose에 한정</td>
      <td>제어 불가 수준의 추상화</td>
      <td>CNI, kubelet, 컨테이너 런타임 등 직접 구성 가능</td>
    </tr>
    <tr>
      <td><strong>비용/인프라 요구</strong></td>
      <td>낮음 (서버 1대)</td>
      <td>로컬 환경 기반</td>
      <td>클라우드 인프라 필요하나 서비스 단위 분산 가능</td>
    </tr>
  </tbody>
</table>

<h3>결론</h3>

<p>kubeadm은 실서비스 운영 환경을 염두에 둔 클러스터 구성에 최적화된 도구이다.</p>

<p>기존 Docker 기반 배포 방식의 구조적 제약과 자동화 한계를 극복하고,</p>

<p>네트워크, 배포 전략, 모니터링, 자원 분리 등 운영에 필요한 구성 요소 전반을 명확하게 제어할 수 있다.</p>

<hr />
<h1>3. 오케스트레이션 전략 및 자동화</h1>

<h2>3.1. 배포 자동화 구성 전략</h2>

<p>GitOps 기반 오케스트레이션을 통해 안정적이고 반복 가능한 배포 프로세스를 구축하였다.</p>

<p>또한 ArgoCD Web UI 및 CLI를 통해 수동 배포, 이력 추적, Rollback이 가능하며, Jenkins 로그를 통해 빌드 상태 확인 및 장애 분석을 수행할 수 있다.</p>

<table>
  <thead>
    <tr>
      <th>구성 요소</th>
      <th>역할</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Jenkins</strong></td>
      <td>CI: 코드 변경 시 이미지 빌드 및 ECR push 수행</td>
    </tr>
    <tr>
      <td><strong>ECR (Elastic Container Registry)</strong></td>
      <td>빌드된 컨테이너 이미지를 저장하고 배포 시 pull</td>
    </tr>
    <tr>
      <td><strong>Helm</strong></td>
      <td>Kubernetes 리소스 선언을 템플릿화하여 환경별 설정 적용</td>
    </tr>
    <tr>
      <td><strong>ArgoCD</strong></td>
      <td>GitOps 기반 CD: GitHub의 Helm chart 변경을 감지해 자동 배포 수행</td>
    </tr>
  </tbody>
</table>

<h3>CI/CD 흐름 요약</h3>

<img width="1100" alt="Image" src="https://github.com/user-attachments/assets/7c64e865-a872-4a67-94d4-0c6c25f669ec" />

<h3>GitOps 구조 이점</h3>

<ul>
  <li>git을 단일 제어 지점으로 사용하여 수동 명령 없이 자동 배포가 가능하며, 변경 이력 추적과 롤백이 용이</li>
  <li>실시간 동기화 상태 관찰 및 배포 상태 관리 가능</li>
</ul>

<hr />

<h2>3.2. 배포 전략: 무중단 및 점진적 반영</h2>

<p>서비스 가용성을 보장하기 위해 Kubernetes의 기본 배포 전략 중 RollingUpdate를 채택하였으며,</p>

<p>배포 중 실패 감지 및 중단 기준 설정을 통해 안정성을 확보하였다.</p>

<table>
  <thead>
    <tr>
      <th>항목</th>
      <th>설정 값 (예시)</th>
      <th>설명</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>strategy.type</code></td>
      <td>RollingUpdate</td>
      <td>기존 파드를 점진적으로 교체</td>
    </tr>
    <tr>
      <td><code>maxUnavailable</code></td>
      <td>1</td>
      <td>동시에 내려갈 수 있는 최대 파드 수</td>
    </tr>
    <tr>
      <td><code>maxSurge</code></td>
      <td>1</td>
      <td>동시에 새로 올라올 수 있는 최대 파드 수</td>
    </tr>
    <tr>
      <td><code>readinessProbe</code></td>
      <td>적용</td>
      <td>새 파드 정상 상태가 될 때까지 서비스 연결 보류</td>
    </tr>
    <tr>
      <td><code>livenessProbe</code></td>
      <td>적용</td>
      <td>비정상 파드 자동 재시작</td>
    </tr>
  </tbody>
</table>

<hr />

<h2>3.3. 구성 자동화 범위</h2>

<p>자동화는 다음 영역까지 포함하여 관리되고 있다:</p>

<ul>
  <li>CI: GitHub Actions 또는 Jenkins에서 코드 커밋 시 자동 빌드 및 이미지 Push</li>
  <li>CD: ArgoCD가 Helm chart repository 변경 감지 시 자동 배포</li>
  <li>Helm value 분리: dev/prod 환경 별로 <code>values-dev.yaml</code>, <code>values-prod.yaml</code>로 설정 분리</li>
  <li>모니터링 대상 등록: Prometheus scrape config는 Helm chart에 포함되어 배포 시 자동 설정됨</li>
</ul>

<hr />
<h1>4. 배포 프로세스 설계</h1>

<h2>4.1. 배포 전 점검 체크리스트</h2>

<table>
  <thead>
    <tr>
      <th>점검 항목</th>
      <th>설명</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>EC2 인스턴스 상태</td>
      <td>Control-plane 및 Worker 노드 정상 상태 확인 (CPU, 메모리, 디스크)</td>
    </tr>
    <tr>
      <td>kubelet 및 네트워크 상태</td>
      <td><code>kubectl get nodes</code>, <code>systemctl status kubelet</code>, Pod 간 통신 확인</td>
    </tr>
    <tr>
      <td>CNI 플러그인</td>
      <td>Calico 또는 Cilium 설치 및 동작 확인</td>
    </tr>
    <tr>
      <td>DNS 구성</td>
      <td>CoreDNS 정상 여부 확인 (<code>kubectl get pods -n kube-system</code>)</td>
    </tr>
    <tr>
      <td>스토리지</td>
      <td>기본 StorageClass 존재 여부 및 PVC 바인딩 가능 상태 확인</td>
    </tr>
    <tr>
      <td>secrets/config</td>
      <td>서비스별 환경 설정 및 인증 정보 사전 구성</td>
    </tr>
    <tr>
      <td>Helm repo</td>
      <td>Helm chart 버전 및 values.yaml 최신 상태 확인</td>
    </tr>
    <tr>
      <td>ArgoCD 상태</td>
      <td>배포 대상 Application이 <code>Synced</code>, <code>Healthy</code> 상태인지 확인</td>
    </tr>
  </tbody>
</table>

<hr />

<h2>4.2. 배포 시나리오</h2>

<p>서비스 배포는 Helm 및 ArgoCD를 기반으로 다음 절차에 따라 진행된다.</p>

<p>(kubeadm 기반 Control-plane 초기화, CNI 구성, 노드 조인은 사전 완료된 상태)</p>

<ol>
  <li>Helm 설치 및 repo 등록</li>
  <li>Namespace별 서비스 배포 (Helm 또는 ArgoCD)</li>
  <li>배포 상태 확인 및 외부 연동 점검</li>
  <li>모니터링 및 로그 수집기 등록</li>
</ol>

<hr />

<h2>4.3. 배포 스크립트 및 실행 흐름</h2>

<h3>공통 Helm 설치 흐름 (Frontend / Backend / AI / Chroma)</h3>

<pre><code>helm repo add myrepo https://your-helm-chart-repo
helm repo update
</code></pre>

<h3>Frontend (React + Nginx)</h3>

<pre><code>helm upgrade --install frontend myrepo/frontend-chart \
  --namespace frontend \
  -f values/frontend-values.yaml
</code></pre>

<ul>
  <li>Nginx reverse proxy로 정적 빌드 파일 서빙</li>
  <li>Ingress 설정 포함</li>
</ul>

<hr />

<h3>Backend (Spring Boot)</h3>

<pre><code>helm upgrade --install backend myrepo/backend-chart \
  --namespace backend \
  -f values/backend-values.yaml
</code></pre>

<ul>
  <li>Java 기반 REST API 서비스</li>
  <li>DB 연결 정보는 secret 또는 configMap으로 주입</li>
  <li><code>readinessProbe</code> 및 <code>livenessProbe</code> 설정 포함</li>
</ul>

<hr />

<h3>AI Server (FastAPI + vLLM)</h3>

<pre><code>helm upgrade --install ai myrepo/ai-chart \
  --namespace ai \
  -f values/ai-values.yaml
</code></pre>

<ul>
  <li>GPU 노드 배치를 위한 <code>nodeSelector</code>, <code>tolerations</code> 설정 포함 가능</li>
  <li>모델 로딩 지연 시간 대비를 위한 <code>initialDelaySeconds</code> 조정</li>
</ul>

<hr />

<h3>ChromaDB</h3>

<pre><code>helm upgrade --install chroma myrepo/chroma-chart \
  --namespace db \
  -f values/chroma-values.yaml
</code></pre>

<ul>
  <li>PersistentVolumeClaim 필요</li>
  <li>서비스 간 내부 DNS 연동을 위한 <code>ClusterIP</code> 서비스 생성</li>
</ul>

<hr />

<h3>DevOps 도구 (Jenkins, ArgoCD)</h3>

<pre><code>helm upgrade --install jenkins myrepo/jenkins-chart \
  --namespace devops \
  -f values/jenkins-values.yaml

helm upgrade --install argocd myrepo/argocd-chart \
  --namespace devops \
  -f values/argocd-values.yaml
</code></pre>

<ul>
  <li>ArgoCD 초기 admin password는 secret에 저장됨</li>
  <li>Jenkins에는 GitHub + ECR 자격 증명 등록 필요</li>
</ul>

<hr />

<h3>ArgoCD Application 정의 공통 구조</h3>

<pre><code>apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: backend
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/your-org/infra-gitops
    targetRevision: HEAD
    path: charts/backend
    helm:
      valueFiles:
        - values/backend-values.yaml
  destination:
    server: https://kubernetes.default.svc
    namespace: backend
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
</code></pre>

<p>※ 위와 동일한 구조로 <code>frontend</code>, <code>ai</code>, <code>chroma</code>, <code>jenkins</code>, <code>argocd</code> 등도 Application 리소스 구성 가능</p>

<hr />

<h2>4.4. 배포 후 점검 항목</h2>

<table>
  <thead>
    <tr>
      <th>항목</th>
      <th>설명</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>kubectl get pods --all-namespaces</code></td>
      <td>모든 서비스의 Pod 상태 확인 (<code>Running</code>, <code>Completed</code>)</td>
    </tr>
    <tr>
      <td><code>kubectl describe pod</code></td>
      <td>readiness/liveness probe, 이벤트 오류 확인</td>
    </tr>
    <tr>
      <td>ArgoCD UI</td>
      <td><code>Healthy</code>, <code>Synced</code> 상태인지 확인</td>
    </tr>
    <tr>
      <td>Ingress 경로</td>
      <td><code>/api</code>, <code>/chat</code>, <code>/docs</code> 등 경로별 응답 확인</td>
    </tr>
    <tr>
      <td>Grafana Dashboard</td>
      <td>신규 파드 및 노드 모니터링 반영 확인</td>
    </tr>
    <tr>
      <td>Loki + Promtail</td>
      <td>로그 수집 정상 여부 및 라벨 지정 확인</td>
    </tr>
  </tbody>
</table>

<hr />
<h1>5. 이미지 및 Helm Chart 구조</h1>

<h2>5.1. 서비스별 Docker 이미지 구성</h2>

<p>각 서비스는 Jenkins를 통해 빌드되고, AWS ECR에 저장된다.</p>

<table>
  <thead>
    <tr>
      <th>서비스</th>
      <th>포트</th>
      <th>특징</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>frontend</strong></td>
      <td>80</td>
      <td>멀티스테이지 빌드, 정적 파일 Nginx 서빙</td>
    </tr>
    <tr>
      <td><strong>backend</strong></td>
      <td>8080</td>
      <td>JAR 파일 기반 단일 빌드</td>
    </tr>
    <tr>
      <td><strong>ai</strong></td>
      <td>8000</td>
      <td>FastAPI + vLLM 실행, Uvicorn 기동</td>
    </tr>
    <tr>
      <td><strong>chroma</strong></td>
      <td>8000</td>
      <td>Python 기반 VectorDB, PVC 사용</td>
    </tr>
    <tr>
      <td><strong>jenkins</strong></td>
      <td>8080</td>
      <td>기본 이미지를 Helm chart로 구성</td>
    </tr>
    <tr>
      <td><strong>argocd</strong></td>
      <td>443</td>
      <td>공식 이미지 사용, values.yaml 커스터마이징</td>
    </tr>
  </tbody>
</table>

<hr />

<h2>5.2. 이미지 저장소(ECR) 및 태그 전략</h2>

<ul>
  <li>모든 이미지 저장소는 AWS ECR로 통일</li>
  <li>리포지토리 구조: <code>1234567890.dkr.ecr.ap-northeast-2.amazonaws.com/{서비스명}</code></li>
  <li>태그 정책:
    <ul>
      <li><code>latest</code>: 최신 개발 버전</li>
      <li><code>{BUILD_NUMBER}</code> 또는 <code>git-sha</code>: 버전 추적용</li>
      <li><code>prod-{날짜}</code>: 운영 반영 이력 관리</li>
    </ul>
  </li>
</ul>

<h3>예시</h3>

<pre><code>frontend → 1234567890.dkr.ecr.ap-northeast-2.amazonaws.com/frontend:latest
backend  → 1234567890.dkr.ecr.ap-northeast-2.amazonaws.com/backend:20240519
ai       → 1234567890.dkr.ecr.ap-northeast-2.amazonaws.com/ai:prod-240520
</code></pre>

<hr />

<h2>5.3. Helm Chart 디렉토리 구조</h2>

<p>Helm chart는 서비스별로 분리되어 있으며, GitOps 방식으로 ArgoCD가 이를 감지하여 자동 배포한다.</p>

<p>또한 values파일을 환경별로 분리하여 개발 환경과 운영 환경을 독립적으로 배포한다.</p>

<pre><code>charts/
├── backend/
│   ├── Chart.yaml
│   ├── values.yaml        # 기본 설정
│   ├── values-dev.yaml    # 개발 환경용
│   └── values-prod.yaml   # 운영 환경용
</code></pre>

<ul>
  <li>배포 시 <code>-f values-dev.yaml</code> 또는 <code>-f values-prod.yaml</code> 명시</li>
  <li>ArgoCD Application 리소스에서 환경에 따라 다른 values 파일을 참조</li>
</ul>

<hr />

<h2>5.4. volumeMount 및 PVC 연동 구조</h2>

<p>ChromaDB는 디스크 기반의 벡터 저장소로, Helm 차트 내에서 PVC와 volumeMount를 자동으로 생성하여 사용한다.</p>

<pre><code># 예시 chroma/templates/deployment.yaml
volumeMounts:
  - mountPath: /data/chroma
    name: chroma-pvc

volumes:
  - name: chroma-pvc
    persistentVolumeClaim:
      claimName: chroma-data
</code></pre>

<pre><code># 예시 chroma/templates/pvc.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: chroma-data
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 10Gi
  storageClassName: standard
</code></pre>

<ul>
  <li>기본 StorageClass(<code>standard</code>)를 사용하며, 필요시 Retain 정책 적용 가능</li>
  <li>추후 StatefulSet 전환 및 고가용성 구성을 고려한 설계 확장 가능</li>
</ul>

<hr />
<h1>6. 네트워크, 모니터링 및 로깅 전략</h1>

<h2>6.1. 네트워크 구성</h2>

<p>클러스터는 Calico CNI와 NGINC Ingress Controller를 기반으로 구성하였으며, 내부 통신은 VXLAN 기반 오버레이 네트워크를 사용하고, 외부 노출은 Ingress를 통해 제어한다.</p>

<hr />

<h2>6.2. 모니터링 구성 (Prometheus + Grafana)</h2>

<p>kube-prometheus-stack을 기반으로 클러스터 상태를 실시간 수집 및 시각화하며, 알림도 함께 설정</p>

<p>Grafana는 기본 포트 3000번에서 실행되며, ID 1860(Node Exporter Full) 등의 대시보드를 임포트하여 시각화 가능</p>

<hr />

<h2>6.3. 로그 수집 및 분석 (Loki + Promtail)</h2>

<p>클러스터 및 애플리케이션 로그를 효율적으로 수집하고 조회하기 위해, Loki와 Promtail을 구성하여 Grafana에서 통합된 로그 시각화를 제공한다.</p>

<hr />

<h2>6.4. 운영 전략</h2>

<ul>
  <li><strong>메트릭 및 로그 필터링</strong>은 namespace, label, pod 기준으로 가능</li>
  <li><strong>AlertManager</strong>를 통한 Slack Webhook 기반 실시간 장애 알림 적용</li>
  <li><strong>Grafana 대시보드</strong>는 dev/prod 환경별로 분리되어 자동 반영되도록 Helm Chart 내 구성됨</li>
</ul>

<hr />
