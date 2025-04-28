<h2>1. 개요 (Overview)</h2>
<p>Docker 기반으로 서비스 기반에서 Kubernetes 기반의 클러스터 환경으로 전환하는데 필요한 Kubeadm 도입 및 클러스터 설계 방안을 다룬다. Kubeadm을 활용한 확장성, 고가용성 및 안정적인 서비스 운영 환경을 마련하여 지속적으로 증가하는 서비스 요구사항을 효과적으로 관리한다.</p>
<h2>2. 도입 배경 및 필요성</h2>
<p>현재 컨테이너 기반으로 운영되고 있는 서비스의 트래픽이 증가하고 있다. 또한 서비스를 지원하기 위한 사이드카가 많아지면서 관리에 어려움을 겪고 있다. 특히 무중단 배포 및 자동 복구 같은 고급 기능 구현이 어려워 Kubernetes 오케스트레이션 도구의 도입이 필요하다.</p>
<p>Kubeadm을 선택한 이유는 Kuberenetes의 표준 구조를 유지하면서 클러스터 설정을 유연하게 구성하기 위함이다. 또한 CI/CD, 모니터링, 보안 설정 등 요구하는 세부적인 통제와 효율적 관리가 가능하다.</p>
<h2>3. 목표 &amp; 적용 범위</h2>
<h3>목표</h3>
<ul>
<li>서비스 확장성 향상 및 안정적인 운영</li>
<li>무중단 서비스 배포 및 자동 복구 기능 확보</li>
<li>Kubernetes 표준 구조 기반의 유연한 클러스터 구성</li>
</ul>
<h3>적용 범위</h3>
<ul>
<li>서비스 운영 환경 (마스터 1개, 워커노드 2개)</li>
<li>Kubernetes 클러스터 관리 (calico CNI, nginx ingress)</li>
<li>배포 자동화 및 관리 (ArgoCD, Jenkins, Helm, App of Apps 패턴)</li>
</ul>
<h2>4. 설계 상세</h2>
<h3>다이어그램</h3>
<p><img src="https://github.com/user-attachments/assets/7187fb7d-7836-4714-a7b6-6bdc78e70727" width="70%" height="70%" /></p>
<h3>배포 파이프라인</h3>
<p><img src="https://github.com/user-attachments/assets/4e3388e9-8a1a-4a9f-b266-4d9f7f2bc7ed" width="30%" height="30%" /></p>
<ol>
<li>Application Developer가 Application Repository에 commit을 날린다.</li>
<li>github webhook이 이를 감지하여 jenkins server에 webhook을 날린다.</li>
<li>jenkins server에서 application image를 빌드 후 container registry에 push한다.</li>
<li>생성된 image의 tag를 GitOps Repository에 반영하여 commit한다.</li>
<li>GitOps Repository를 Observe하고 있던 Argo CD가 변경사항을 가져온다.</li>
<li>Argo CD는 변경된 사항을 반영하여 kubernetes에 Sync한다.</li>
</ol>
<h3>노드 및 파드 구성도</h3>
<p><img src="https://github.com/user-attachments/assets/dea2f96a-bf0b-43af-af42-4fcb576c057f" width="70%" height="70%" /></p>
<h3><strong>Kubadm 클러스터 구성</strong></h3>
<p><strong>네트워크</strong></p>
<p>클러스터의 네트워크 구성에는 CNI 플러그인으로 <strong>Calico</strong>를 사용한다. <code>kubeadm</code>으로 클러스터를 초기화한 뒤, 공식에서 제공하는 Calico 매니페스트를 적용하여 CNI를 구성한다. Kubernetes의 NetworkPolicy를 기본적으로 지원해 보안 제어가 가능하고, 필요 시 더 정교한 정책도 적용할 수 있어 유연성이 뛰어나다.</p>
<p><strong>다른 도구와의 비교</strong></p>
<ul>
<li>Flannel vs Calico
<ul>
<li>Flannel은 오버레이만 제공하는 단순한 구조지만 NetworkPolicy가 없다.</li>
<li>Calico는 동일한 수준의 간단한 설치도 가능하면서 정책, 성능 모두 압도적이다.</li>
</ul>
</li>
<li>Cilium vs Calico
<ul>
<li>Cilium은 L7, eBPF, Service Mesh까지 되는 하이엔드 솔루션이지만,
구성과 트러블슈팅이 어렵고, 커널 호환성 이슈도 종종 있다.</li>
<li>Calico는 eBPF도 지원하면서, 안정성과 운영 난이도는 낮다.</li>
</ul>
</li>
<li>Weave vs Calico
<ul>
<li>Weave는 설치 간편하고 시각화 도구도 예쁘지만, 대규모 운영에는 부적합하고 <strong>성능이 낮다</strong>.</li>
<li>Calico는 스케일 아웃에 강하고, 성능 손실이 적다.</li>
</ul>
</li>
<li>Canal vs Calico
<ul>
<li>Canal은 Flannel + Calico 조합이지만, 결국 Calico에서 제공하는 기능 일부만 쓰는 구조고 BGP, eBPF는 사용하지 않는다</li>
</ul>
</li>
</ul>
<p><strong>모니터링</strong></p>
<p>Prometheus를 메트릭 수집과 알림 시스템으로 채택했다. 채택한 가장 큰 이유는 자가-호스팅 환경에서도 손쉽게 설치하고 유지할 수 있다는 점이다. Helm 차트를 한 번 배포하면 설치·업데이트가 모두 GitOps 파이프라인에 자연스럽게 녹아들고, 이후 버전 관리까지 코드로 일관되게 처리된다. 게다가 Prometheus는 Service Discovery 기능과 Exporter 연동 기능을 갖추고 있어, Pod IP가 바뀌어도 메트릭 수집이 자동으로 따라붙는다. Alertmanager가 기본 내장돼 있어 규칙만 정의하면 즉시 Discord Webhook으로 경보를 보낼 수 있다.</p>
<p>시각화 층에는 Grafana를 선택했다. Grafana는 Prometheus가 수집한 메트릭뿐 아니라 Loki의 로그 트레이스, CloudWatch 등 데이터 소스를 한 대시보드에서 자유롭게 조합할 수 있어 풀스택 관찰을 단일 화면에 집약할 수 있다. 대시보드 정의를 JSON 파일로 내보내 Git 리포지터리에 커밋하면 Argo CD가 자동으로 동기화해 주기 때문에, 대시보드 자체도 쿠버네티스 리소스처럼 형상 관리·롤백이 가능하다. 또한 SLA 지표, 배포 이벤트 주석, 시간 범위나 네임스페이스 필터 같은 기능을 패널 변수만으로 손쉽게 추가할 수 있다.</p>
<p><strong>다른 도구와의 비교</strong></p>
<p>Google Cloud Monitoring (Ops Agent) vs Prometheus</p>
<ul>
<li>Google Cloud Monitoring : GKE 노드에 Ops Agent를 설치하면 GCP 서비스 지표를 자동 수집하지만, 자체 애플리케이션 메트릭은 추가로 <code>custom.googleapis.com</code> 형식으로 전송해야 하며, 데이터·알림 모두 샘플·MiB 단위 과금이라 빈번한 스크래핑·초단위 알림에 비용 부담이 커질 수 있다.</li>
<li>Prometheus : <code>kube-prometheus-stack</code> Helm 한 번으로 설치 후 Service Discovery가 자동 동작하고, 원하는 15초 스크래핑·초단위 Alertmanager 알람도 추가 비용 없이 처리된다.</li>
</ul>
<p>Datadog vs Prometheus</p>
<ul>
<li>Datadog : Agent 하나로 인프라·APM·RUM을 한 번에 볼 수 있고 UI·ML 알람이 훌륭하지만 호스트·DPM 단위 과금이라 노드·트래픽이 늘면 비용이 급증할 수 있다.</li>
<li>Prometheus : 오픈소스라 라이선스 비용이 0원이며, 필요한 기능은 Pyroscope·Tempo 등 CNCF 프로젝트로 단계적 도입이 가능해 초기 투자 비용이 낮다.</li>
</ul>
<p>InfluxDB(+Telegraf) vs Prometheus</p>
<ul>
<li>InfluxDB : Flux 쿼리로 복잡한 시계열 계산이 가능하지만, Kubernetes Exporter·Alertmanager 생태계가 상대적으로 빈약하다.</li>
<li>Prometheus : kube-state-metrics·node-exporter 등 공식 Exporter가 풍부하고, Alertmanager를 통해 Discord Webhook으로 즉시 알림을 전송할 수 있다.</li>
</ul>
<p>Kibana vs Grafana</p>
<ul>
<li>Kibana : Elasticsearch 로그 탐색·SIEM 분석에 강하지만 메트릭·트레이스 합성은 유료 X-Pack에 의존한다.</li>
<li>Grafana : Loki 플러그인으로 로그·트레이스를 같은 패널에 얹고, 패널 조건을 Discord으로 직접 알림 보낼 수 있다.</li>
</ul>
<p><strong>부가 도구</strong></p>
<ul>
<li>cAdvisor : 컨테이너/Pod 단위의 CPU·메모리·디스크·네트워크 실사용량을 실시간으로 수집해 <code>/metrics/cadvisor</code> 엔드포인트로 노출한다. <code>kubelet</code>에 기본 내장돼 별도 데몬을 설치할 필요가 없고, <code>kube-prometheus-stack</code>이 배포하는 <code>kubelet</code> ServiceMonitor가 자동으로 스크랩한다.</li>
<li>Promtail : Loki 계열의 공식 로그 수집 에이전트. DaemonSet 배포로 노드 로컬 로그 파일과 컨테이너 <code>stdout</code>을 실시간 tail하며, Prometheus와 동일한 <code>scrape_configs</code>/서비스 디스커버리 문법을 사용해 Pod 라벨을 그대로 로그 라벨로 승계한다.</li>
<li>Node Exporter : 리눅스 노드(OS) 레벨의 CPU, 메모리, 파일시스템, 네트워크, 커널 pressure stall(PSI) 등 하드웨어·커널 지표를 수집한다. 역시 DaemonSet 하나면 모든 워커 노드가 커버된다.</li>
<li>kube-state-metrics (KSM) : Kubernetes API Server를 Subscribe 해 Deployment·Pod·HPA·PVC 등 오브젝트의 스펙과 상태를 메트릭으로 변환한다.</li>
</ul>
<p><strong>CI/CD - GitOps</strong></p>
<p>Jenkins를 CI 도구로 선택했다. 선택한 이유는 유연성과 확장성 때문이다. GitHub Webhook이 커밋을 감지하면 Jenkins가 즉시 빌드를 실행하고, 결과물인 컨테이너 이미지를 Docker Registry(GAR 등)에 푸시한다. 플러그인을 통해 다양한 SCM과 손쉽게 통합할 수 있어 복잡한 빌드·배포 파이프라인을 구성하기 용이하다.</p>
<p>Argo CD는 Kubernetes 환경에서 GitOps를 구현하기 위해 도입되었다. 애플리케이션과 인프라 정의를 Git 저장소에 선언적으로 관리한 뒤, Argo CD가 레포지토리를 지속적으로 모니터링해 변경 내용을 클러스터 상태에 자동으로 반영한다. 덕분에 배포 이력과 현재 상태를 모두 Git으로 추적할 수 있어 감사·검토가 쉬워지고, 문제가 발생하면 원하는 시점의 커밋으로 손쉽게 롤백할 수 있다. Git을 원본 진실 저장소로 삼아 변경 과정을 투명하게 기록하고, 배포 자동화까지 아우르는 점이 Argo CD를 선택한 핵심 이유다.</p>
<p><strong>다른 도구와의 비교</strong></p>
<p>Jenkins vs GitHub Actions</p>
<ul>
<li>Jenkins는 복잡한 워크플로우를 처리하거나 대규모 환경에 적합한 도구로, 시각적인 UI를 통해 파이프라인의 상태를 직관적으로 확인할 수 있다. 또한, 다양한 상황에 대응할 수 있는 레퍼런스와 커뮤니티 자료가 풍부하다는 강점이 있다. 반면 GitHub Actions는 GitHub과 연동성이 높고 간편한 설정으로 사용할 수 있지만, 대규모 환경에서는 복잡한 파이프라인 구성의 유연성과 외부 시스템과의 통합 측면에서 제약이 있으며, 실행 환경 커스터마이징이 제한적이다.</li>
</ul>
<p>ArgoCD vs Flux</p>
<ul>
<li>ArgoCD는 GitOps 도구 중에서도 직관적인 GUI를 제공하여 배포 상태를 시각적으로 모니터링하고 관리하기에 용이하다. Flux에 비해 웹 기반의 사용자 친화적인 인터페이스를 통해 변경 이력, 동기화 상태, 배포 오류 등을 한눈에 파악할 수 있어, 팀 단위 협업이나 운영 환경에서 특히 효율적이다. Flux는 커맨드라인과 YAML 중심의 선언적 설정 방식에 강점을 가지지만 웹 UI가 기본 제공되지 않아 시각적 피드백이 부족하고 상태 확인이나 문제 추적이 어려울 수 있으며, 학습 곡선이 상대적으로 높다는 단점이 있다. 이러한 점에서 시각적 관리 편의성과 접근성이 중요한 프로젝트에는 ArgoCD가 더 적합하다.</li>
</ul>
<h3>운영정책</h3>
<p><strong>kubeadm 초기화 파라미터</strong></p>
<pre><code class="language-bash">sudo kubeadm init \\
--pod-network-cidr=10.96.0.0/12 \\
--apiserver-advertise-address=172.16.211.110
</code></pre>

옵션 | 의미
-- | --
--pod-network-cidr | CNI(Flannel/Calico) 오버레이 대역
--apiserver-advertise-address | Master node 주소


<h2>5. 한계 및 리스크</h2>
<ul>
<li>초기 구축 단계에서의 수동 설정 필요성 존재 (스토리지 구성, 네트워크 설정 등)</li>
<li>클러스터 운영을 위한 Kubernetes 전문 지식 필수</li>
<li>외부 스토리지 및 볼륨 공유 설정 제한 가능성 존재 (Cloud Native Storage 솔루션 필요)</li>
</ul>
<h2>6. 기대 효과 &amp; 적용 후 평가</h2>
<h3>기대 효과</h3>
<ul>
<li>서비스의 높은 가용성 확보 및 장애 대응력 강화</li>
<li>확장성 향상을 통해 트래픽 증가에 유연한 대응 가능</li>
<li>무중단 배포 및 서비스 중단 최소화</li>
</ul>
<h3>적용 후 평가</h3>
<ul>
<li>클러스터 운영 시 모니터링 시스템을 활용하여 가용성 및 성능 지표 평가</li>
<li>장애 발생 시 복구 시간 및 자동 복구 효과 평가</li>
<li>지속적이고 빈번한 배포 자동화로 서비스 출시 속도 향상 평가</li>
</ul>
<h2>7. 결론 및 향후 계획</h2>
<p>본 설계를 통해 Kubernetes 기반의 고가용성 및 확장 가능한 클러스터 환경을 구축하고, 안정적인 서비스 운영 환경을 확보할 수 있을 것으로 기대한다. 향후 계획으로는:</p>
<ul>
<li>Control Plane 고가용성을 위한 EKS 도입</li>
<li>Kubernetes 고급 기능 추가 도입 검토 (예: 서비스 메시, 고급 모니터링 등)</li>
<li>서비스 규모 확대에 따른 노드 추가 및 클러스터 확장 전략 수립</li>
<li>주기적인 재평가를 통한 클러스터 운영 최적화 및 성능 개선을 지속적으로 수행할 예정이다.</li>
</ul>
<!-- notionvc: 9f6bb4a2-b791-4f77-8a6c-5d86e13ec441 -->