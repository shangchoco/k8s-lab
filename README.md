# Kubernetes 실습 프로젝트 — Ingress 환경 구성

## 📌 프로젝트 개요

### 🎯 목적
Kind 기반 Kubernetes 클러스터 환경에서  
Deployment → Service → Ingress 구조를 직접 구성하고,  
도메인 기반 라우팅 및 네트워크 흐름을 이해하는 것을 목표로 한다.

로컬 환경에서 실제 운영 환경과 유사한 Layer 7(L7) 라우팅 구조를 구성하며,
Ingress Controller의 동작 방식과 Kubernetes 내부 트래픽 흐름을 학습한다.

---

## 🧱 핵심 기술 스택

- Kubernetes
- Kind
- NGINX Ingress Controller
- Deployment
- Service (ClusterIP)
- Ingress
- DNS / Hosts Mapping
- Port Forwarding

---

## 🏗 아키텍처 구조

```text
Browser Request
        ↓
hello.local:8080
        ↓
Ingress Controller (NGINX)
        ↓
Service (ClusterIP)
        ↓
Pod (hello-world)

📅 Day 02 — NGINX Ingress Controller 설치 및 트러블슈팅
🎯 목표

Kind 클러스터에
NGINX Ingress Controller를 설치하고,
Ingress 기반 라우팅 환경을 구성한다.

⚙️ 수행 작업
1. Ingress Controller 설치
kubectl apply -f \
https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml

❌ 발생한 문제

Ingress Controller 설치 과정에서 아래와 같은 OpenAPI validation 에러가 발생했다.

error validating "...": failed to download openapi:
Get "https://127.0.0.1:63798/openapi/v2":
dial tcp 127.0.0.1:63798:
connectex: No connection could be made because the target machine actively refused it.

🔍 원인 분석
원인 1 — Docker Engine 미실행

Docker Desktop이 실행되지 않은 상태였으며,
Kind 클러스터의 Node 컨테이너 역시 비활성화된 상태였다.

Kind는 Docker 기반 Kubernetes 클러스터이므로,
Docker daemon이 중지되면 Kubernetes Node도 함께 종료된다.

원인 2 — Kubernetes API Server 통신 실패

클러스터 Node가 실행되지 않아,
kubectl이 Kubernetes API Server와 통신할 수 없는 상태였다.

전체 흐름은 아래와 같았다.

kubectl
   ↓
Kubernetes API Server
   ↓
Kind Node Container
   ↓
Docker Daemon

즉, Docker daemon 중지로 인해
API Server 연결 자체가 실패한 상황이었다.

✅ 해결 방법
1. Docker Desktop 실행

Docker daemon을 활성화하여
Kind 클러스터 컨테이너를 정상 상태로 복구했다.

2. 클러스터 상태 확인
docker ps
kubectl get nodes

Node 상태가 정상적으로 복구된 것을 확인했다.

3. Ingress Controller 재설치
kubectl apply -f \
https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml

설치 이후 Ingress Controller Pod가 정상 실행되는 것을 확인했다.

kubectl get pods -n ingress-nginx

🚀 애플리케이션 배포
1. Deployment 적용
kubectl apply -f hello-deployment.yaml
역할
Pod Replica 관리
애플리케이션 배포 및 상태 유지
Label 기반 관리 수행

2. Service 적용
kubectl apply -f hello-service.yaml
역할
Pod에 대한 내부 접근 제공
ClusterIP 기반 내부 로드밸런싱 수행
Deployment와 느슨한 결합(Loose Coupling) 구성

3. Ingress 적용
kubectl apply -f hello-ingress.yaml
역할
Host 기반 Layer 7 라우팅 수행
외부 요청을 Service로 전달
도메인 기반 접근 제어

4. Port Forwarding 설정
kubectl port-forward \
--namespace ingress-nginx \
service/ingress-nginx-controller 8080:80

❌ 이슈 2 — 404 Not Found 대응
🔍 원인 분석

브라우저 접근 시 404 Not Found가 발생했다.

원인은:

Ingress의 rules.host
브라우저 요청의 Host Header

가 서로 일치하지 않았기 때문이었다.

Ingress는 Layer 7(L7) 레벨에서
Host Header 기반 라우팅을 수행하므로,
Host 값이 일치하지 않으면 요청이 매칭되지 않는다.

✅ 해결 방법

Windows hosts 파일에 아래 내용을 추가했다.

127.0.0.1 hello.local

이를 통해 브라우저의 hello.local 요청이
로컬 Kubernetes 클러스터로 라우팅되도록 구성했다.

🌐 접속 확인

브라우저에서 아래 주소로 접근하여 정상 동작을 확인했다.

http://hello.local:8080
📘 학습한 내용
Kubernetes 네트워크 흐름 이해

아래 흐름을 직접 구성하고 테스트하며 이해했다.

DNS
→ Hosts File
→ Port Forwarding
→ Ingress
→ Service
→ Pod
Ingress 동작 원리 이해

Ingress는:

Layer 7(L7) Proxy 역할 수행
Host Header 기반 라우팅 수행
외부 트래픽을 Kubernetes 내부 Service로 전달

한다는 점을 실제 테스트를 통해 학습했다.

트러블슈팅 관점에서 배운 점

Kubernetes 문제 발생 시:
단순히 YAML 설정만 확인하는 것이 아니라,

아래 계층을 순서대로 점검하는 습관이 중요하다는 것을 배웠다.

Docker / Container Runtime 상태
Kubernetes Cluster 상태
Node 상태
Pod 상태
Service 연결 상태
Ingress 및 Network 흐름
DNS / Host Header 문제 여부

✅ 최종 결과
Kind 기반 Kubernetes 클러스터 구성 완료
NGINX Ingress Controller 설치 완료
Deployment → Service → Ingress 구조 구성 완료
Host 기반 라우팅 정상 동작 확인
hello.local 도메인 기반 접근 성공
Kubernetes 네트워크 흐름 및 Ingress 동작 원리 학습 완료

📅 Day 03 — 애플리케이션 가용성 강화: Health Check Probes 구현
🎯 목표

readinessProbe와 livenessProbe를 구현하여 애플리케이션의 상태를 쿠버네티스가 능동적으로 관리하게 한다.

장애 발생 시 '자가 치유(Self-healing)' 메커니즘을 검증하고, 트래픽 제어 원리를 이해한다.

⚙️ 수행 작업

Deployment YAML 설정: livenessProbe와 readinessProbe 항목 추가.

리소스 제한 설정: resources (requests/limits)를 추가하여 클러스터 자원 관리 최적화.

장애 시뮬레이션: 강제 파드 삭제(kubectl delete) 및 프로세스 종료를 통한 복구 동작 확인.

❌ 발생한 문제

Liveness probe 실패: initialDelaySeconds 설정이 너무 짧아,
애플리케이션이 준비되기 전 Probe가 실패하여 Error 상태로 진입하는 현상 발생.

경로 오인: /healthz 경로를 명시적으로 호출했으나, 애플리케이션(이미지)이 해당 경로를 명확히 인지하지 못할 경우
404 에러로 인해 컨테이너가 무한 재시작되는 현상 확인.

🔍 원인 분석

원인 1 — Probe 타임아웃: 컨테이너 시작 시 애플리케이션이 구동되는 속도보다 Probe 체크 주기가 빨라,
'준비되지 않음'을 '장애'로 오판함.

원인 2 — 경로 설정 중요성: livenessProbe는 애플리케이션의 프로세스 생존을 확인하는 관리용 엔드포인트여야 하는데,
        애플리케이션 응답이 없는 경로를 지정하면 쿠버네티스가 이를 시스템 장애로 간주하고 Restart 루프를 유발함.

✅ 해결 방법

Probe 설정 세분화:

initialDelaySeconds를 조정하여 컨테이너 구동 시간을 확보.

failureThreshold를 설정하여 1회성 네트워크 오차에 파드가 죽지 않도록 방지.

경로 분리 운영:

readinessProbe: 사용자가 접속하는 메인 경로(/)를 설정하여 서비스 준비 여부 확인.

livenessProbe: 시스템 생존 여부 확인용으로 /healthz 경로 활용.

🚀 검증 결과

자가 치유(Self-healing) 확인: 파드를 삭제했을 때, 쿠버네티스가 즉시 이를 감지하고
새로운 파드를 자동으로 생성하여 replicas: 2 상태를 유지하는 것을 확인.

무중단 배포(Rolling Update) 확인: 새 설정을 적용할 때,
Readiness Probe가 1/1로 통과하기 전까지는 트래픽이 유입되지 않음을 확인.

📘 학습한 내용

애플리케이션 가용성 제어: 파드가 정상적으로 구동 중인지, 서비스 가능한 상태인지를 쿠버네티스에게 명확히 알려주는 것이 운영의 핵심임을 이해.

선언적 상태 관리(Declarative Configuration): replicas: 2를 선언하면, 시스템 장애나 삭제 등의 변수가 발생해도
쿠버네티스가 지속적으로 '원하는 상태(Desired State)'를 복구한다는 점을 실습을 통해 체득.

리소스 관리의 중요성: resources 제한을 통해 특정 파드가 자원을 독점하여 노드 전체를 마비시키는 상황을 예방할 수 있음을 확인.

✅ 최종 결과

애플리케이션 상태 모니터링 시스템 구축 완료

자가 치유 및 무중단 배포 메커니즘 검증 완료

운영 환경을 고려한 Probe 상세 설정(initialDelay, failureThreshold) 적용 완료

📅 Day 03 (추가) — 쿠버네티스 장애 대응 및 상태 확인 기법
🎯 목표

kubectl 명령어를 활용하여 클러스터 내 리소스 상태를 능동적으로 추적한다.

장애 발생 시 로그 분석을 통해 근본 원인(Root Cause)을 빠르게 파악하고 해결하는 실전 대응 능력을 배양한다.

⚙️ 수행 작업

상태 모니터링 연습: get, describe를 활용한 파드 상태 및 이벤트 추적 실습.

로그 분석 연습: logs 명령어를 통한 애플리케이션 내부 에러 메시지 확인.

장애 시뮬레이션: 고의적인 잘못된 이미지 태그(nginx:nonexistent-tag) 배포를 통한 ErrImagePull 장애 대응 테스트.

❌ 발생한 문제 (장애 시뮬레이션)

파드 생성 후 상태가 ErrImagePull 및 ImagePullBackOff로 변경되며 정상 구동되지 않음.

🔍 원인 분석

원인 1 — 이미지 참조 오류: kubectl describe를 통해 확인한 결과,
        도커 레지스트리(Docker Hub)에 존재하지 않는 이미지 태그(nonexistent-tag)를 참조하고 있었음.

원인 2 — Back-off 메커니즘: 이미지 풀 실패가 반복되자 쿠버네티스가 리소스 낭비를 방지하기 위해
        재시도 간격을 점진적으로 늘리는 'Back-off' 정책을 수행함.

✅ 해결 방법

원인 식별: kubectl describe pod <파드명> 명령어의 하단 Events 섹션을 분석하여 not found 에러 메시지 확인.

조치: 근본 원인인 잘못된 이미지 정의를 확인 후, 해당 파드를 삭제(kubectl delete pod <파드명>)하여 정상 상태로 정리.

🚀 검증 결과

단순히 파드의 STATUS만 보는 것이 아니라, Events 로그와 logs를 조합하여 장애의 정확한 지점을 찾아내는 수사 로직 확립.

📘 학습한 내용

트러블슈팅 수사 로직: 장애 발생 시 get → describe(Events 분석) → logs(상세 메시지 확인) 순서로 점검하는 표준 절차 체득.

상태 코드 이해:

ErrImagePull: 이미지 다운로드 자체의 실패(오타, 권한 문제 등).

ImagePullBackOff: 반복되는 실패로 인한 쿠버네티스의 재시도 유예 상태.

운영 습관: 단순 YAML 확인을 넘어, 클러스터의 내부 이벤트 로그를 신뢰하고 우선적으로 분석하는 엔지니어링 마인드셋 배양.

✅ 최종 결과

Kubernetes 주요 디버깅 명령어(get, describe, logs) 숙달.

장애 로그 분석을 통한 근본 원인 파악 능력 배양.

비정상 파드(Broken Pod) 발생 시 단계별 대응 절차(SOP) 내재화.

📅 Day 04 — Helm을 활용한 애플리케이션 패키징 및 표준화
🎯 목표

기존의 수동 YAML 배포 방식을 탈피하고, Helm을 활용하여 재사용 가능한 차트(Chart) 구조로 전환한다.

환경(Environment)별 설정을 분리하여 운영 효율성을 극대화한다.

⚙️ 수행 작업

Helm 설치: winget을 통해 Helm v4.2.0 설치 및 환경 설정.

차트 생성: helm create hello-lab을 통해 쿠버네티스 표준 패키지 구조 생성.

템플릿화: 하드코딩된 YAML 설정값을 values.yaml 변수로 추출.

Dry-run 검증: helm install --dry-run을 통해 배포 전 생성될 YAML 구조 검증.

❌ 발생한 문제

이름 중복 문제: helm install 시 에러로 인해 실패한 릴리스가 '사용 중' 상태로 남아 재설치 불가능.

리소스 충돌 문제: 기존 수동으로 생성한 Ingress와 Helm으로 배포하려는 Ingress 간의 Host 경로 중복 발생.

🔍 원인 분석

원인 1 (릴리스 중복): Helm은 실패한 릴리스라도 내부적으로 이름을 선점하여 기록(Release Name)을 남김.

원인 2 (리소스 충돌): 쿠버네티스 Ingress Controller는 동일한 Host와 Path를 가진 리소스가
                    중복되는 것을 허용하지 않아 admission webhook을 통해 요청을 거부함.

✅ 해결 방법

릴리스 기록 삭제: helm uninstall my-app 명령어를 통해
                실패한 릴리스 기록을 강제 삭제하여 이름 선점 상태 해제.

기존 리소스 정리: kubectl delete ingress hello-ingress를 통해
                구형 수동 리소스를 제거하여 새로운 Helm Chart 배포를 위한 환경 확보.

표준 배포: helm install my-app ./hello-lab 실행으로 클러스터 정상 배포 완료.

🚀 검증 결과

kubectl get pods,svc,ingress를 통해 Helm이 관리하는 리소스들이 정상적으로 배포됨을 확인.

[http://hello.local](http://hello.local) 접속 시 "Welcome to nginx!" 페이지 확인을 통해
Ingress 기반 라우팅이 Helm 패키징 환경에서도 동일하게 작동함 확인.

📘 학습한 내용

패키징의 중요성: 수동 YAML 관리의 파편화를 방지하고, 설정과 로직을 분리하는 Helm의 핵심 철학 이해.

Release 관리: install, uninstall을 통한 애플리케이션 생명주기 관리 습관 체득.

엔지니어링 마인드셋: 실패한 배포(Failed Release)와 리소스 충돌 시의 표준 대응 SOP 내재화.

✅ 최종 결과

Helm Chart 기반의 재사용 가능한 서비스 배포 표준 구축 완료.

수동 리소스 정리 및 Helm 통합 관리 환경으로의 전환 완료.

Kubernetes 환경에서의 자동화된 배포 프로세스 이해도 증대.

📅 Day 05 — Helm 템플릿 고급 파라미터화 및 배포 제어
🎯 목표
하드코딩된 YAML 설정(리소스 제한, 환경 변수, 프로브 설정)을 Helm 차트의 values.yaml로 완전히 파라미터화하여,
설정 파일만으로 배포 환경을 제어할 수 있도록 표준화한다.

⚙️ 수행 작업
values.yaml 구조 재설계: env, resources, livenessProbe, readinessProbe 블록 정의.

템플릿 엔진 적용: deployment.yaml 내 range, toYaml 구문을 사용하여 동적 변수 주입.

배포 검증: helm template을 통한 YAML 미리보기 및 helm upgrade를 통한 실시간 운영 환경 업데이트 실습.

❌ 발생한 문제
Map keys must be unique 에러: values.yaml 내 주석 처리된 기존 resources 항목과 새로 추가한 설정이 충돌하여 발생.

parse error (unexpected {{- end }}): deployment.yaml
내 루프문(range) 종료와 리소스 블록 중복 선언으로 인해 문법 오류 발생.

field not declared in schema (스키마 오류): values.yaml의 Probe 구조와 쿠버네티스 표준 스키마 불일치.
httpGet 안에 initialDelaySeconds를 포함시켜 발생한 구조적 문제.

🔍 원인 분석
중복 선언: YAML은 같은 레벨의 키를 중복 허용하지 않음.

구조적 불일치: httpGet은 프로브의 하위 속성일 뿐, initialDelaySeconds 등과는 동등한 레벨(Probe의 하위)이어야 함을 확인.

✅ 해결 방법
YAML 정리: values.yaml 내 중복된 키를 삭제하고 설정값을 단일화하여 문법 오류 해결.

템플릿 정교화: deployment.yaml에서 중복된 resources 블록을 제거하고, range 및 end 문법을 올바른 범주로 수정.

스키마 최적화:

values.yaml의 Probe 구조를 httpGet과 속성들이 나란히 위치하도록 재배치.

템플릿(deployment.yaml)에서 변수 위치를 {{ .Values.livenessProbe.httpGet.path }} 등으로 명시하여 구조적 안정성 확보.

🚀 검증 결과
helm template을 통해 생성된 YAML이 쿠버네티스 표준 스키마를 완벽히 준수함을 확인.

helm upgrade my-app ./hello-lab 실행 시 서비스 무중단으로 정상 업데이트 성공.

📘 학습한 내용
IaC(Infrastructure as Code)의 꽃: 설정 파일(values.yaml) 수정만으로 리소스와 상태 제어(Probe)를 즉시 배포할 수 있음을 체득.

Helm 템플릿 트러블슈팅: helm template을 활용한 배포 전 YAML 검증 프로세스의 중요성.

쿠버네티스 스키마 이해: Probe 등 리소스 정의 시 계층 구조가 배포 성공을 결정짓는 핵심 요소임을 이해.

✅ 최종 결과
설정 중심의 고도화된 Helm 차트 패키징 완료.

무중단 배포(helm upgrade) 및 설정 업데이트 자동화 환경 구축 완료.

📅 Day 06 — 환경별 설정 오버라이드 (values.yaml 표준화)
🎯 목표
하나의 Helm 차트를 사용하여 values-dev.yaml과 values-prod.yaml 등 환경별 특성에 맞는 설정을 동적으로 주입하고 관리한다.

⚙️ 수행 작업
환경별 설정 파일 생성: 리소스 용량과 Replica 수 등을 다르게 정의한 values-dev.yaml 작성.

Helm 오버라이드 실습: helm upgrade 명령 시 -f 옵션을 다중으로 사용하여
                    기본값(values.yaml)과 환경값(values-dev.yaml)을 병합(Merge) 배포.

❌ 발생한 문제
파일 경로 참조 오류: 현재 터미널 경로와 설정 파일 위치의 불일치로 인한 file not found 발생.

Ingress 리소스 충돌: 동일한 Host(hello.local)와 Path(/)를 사용하는 리소스가 클러스터 내에 중복 배포되어 403/Forbidden 에러 발생.

🔍 원인 분석
Helm의 병합 전략: Helm은 -f 인자를 순차적으로 읽으며
                뒤에 오는 파일이 앞의 설정을 덮어쓰는(Override) 방식으로 동작함을 이해.
쿠버네티스 리소스 유일성: 동일한 Ingress 규칙(Host+Path)은 클러스터 내에서 중복 배포될 수 없음.

✅ 해결 방법
경로 지정 최적화: 터미널을 차트 루트 디렉토리(hello-lab)로 이동하거나,
명확한 상대 경로(./hello-lab/values-dev.yaml)를 사용하여 Helm이 파일을 정확히 인식하도록 함.

리소스 정리: helm uninstall 명령을 통해 이전 릴리스를 완전히 제거하여 Ingress 리소스 선점 문제를 해결함.

환경별 배포: helm upgrade --install <릴리스명> . -f values.yaml -f values-dev.yaml 명령을 통해 설정 분리 배포 성공.

🚀 검증 결과
helm upgrade 실행 결과, 성공적으로 values-dev.yaml의 설정이 반영됨.

여러 환경의 설정을 하나의 차트 내에서 깔끔하게 관리할 수 있는 구조 확보.

📘 학습한 내용
오버라이드 원리: values.yaml(기본) + values-env.yaml(상세) 병합 구조를 통해 운영 효율성 극대화.

IaC 환경 관리: 동일 애플리케이션의 개발/운영 환경 분리 표준 정립.

트러블슈팅 내공: 릴리스 기록과 리소스 충돌 발생 시의 대응 표준 SOP 확립.

✅ 최종 결과
환경별 설정 오버라이드 체계 구축 완료.

실무 수준의 Helm 배포 파이프라인(기본값 + 환경 오버라이드) 구현 성공.

📅 Day 07 — Helm 생명주기 관리 및 배포 자동화
🎯 목표
Helm의 생명주기 명령어(template, install, upgrade, rollback, history)를 활용하여 배포 프로세스를 표준화하고
장애 발생 시 즉각적으로 시스템을 이전 상태로 복구하는 대응 체계를 확립한다.

⚙️ 수행 작업
템플릿 검증: helm template을 사용하여 실제 배포 전 YAML 구조를 정밀하게 검토.

버전 업데이트: --set 옵션을 사용하여 파일 수정 없이 실시간으로 배포 설정을 변경(Upgrade).

롤백 실습: 잘못된 설정으로 배포된 상황을 가정하여, rollback 명령어로 안정된 이전 버전으로 즉시 복구.

이력 관리: helm history를 통해 릴리스 버전별 배포 이력을 조회하고 관리.

❌ 발생한 문제
릴리스 덮어쓰기 혼선: 배포 설정 변경 후, 어떤 설정이 적용되었는지 히스토리 상에서 명확히 구분되지 않는 상황 발생.

파일 경로 참조 오류: 배포 명령어 실행 시 values.yaml을 찾지 못하는 경로 참조 문제 재발생.

🔍 원인 분석
운영 프로세스 부재: 배포 단위(Revision) 관리에 대한 이해가 부족하여, 히스토리 추적의 중요성을 간과함.

경로 지정: Helm 차트 루트 디렉토리가 아닌 상위 경로에서 명령어를 실행하여 파일 시스템 접근 실패.

✅ 해결 방법
폴더 표준화: cd hello-lab을 통해 차트 디렉토리를 작업 기준으로 삼아 모든 명령어를 실행.

롤백 프로세스 SOP: helm history를 주기적으로 확인하고,
                 배포 후 이상 징후 발생 시 rollback <릴리스명>  명령어를 즉시 수행하도록 대응 절차 수립.

🚀 검증 결과
helm history 명령어를 통해 배포 시점, 상태(superseded/deployed), 변경 내용을 완벽하게 추적 확인.

rollback을 통해 3번 배포에서 1번 배포 상태로 즉시 복구되는 '자가 복구' 프로세스 완료.

📘 학습한 내용
릴리스 생명주기(Lifecycle): Helm을 통한 Install-Upgrade-Rollback의 표준 배포 사이클 체득.

안전장치 확보: 장애 발생 시 즉각적인 롤백이 가능하도록 설정된 운영 환경의 중요성 인식.

운영 히스토리 관리: helm history가 왜 협업과 운영에서 '가장 강력한 무기'인지 이해.

✅ 최종 결과
쿠버네티스 애플리케이션의 전체 생명주기 관리 시스템 구축 완료.

배포 이력 관리 및 장애 시 즉각 복구 체계(SOP) 내재화 완료.
