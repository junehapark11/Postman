<div align="center">

# Contrabass API Test Collection

### OpenStack CMP 회귀 테스트 · Postman v2.0

[![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)](https://www.postman.com/)
[![Requests](https://img.shields.io/badge/API_Requests-140+-blue?style=for-the-badge)]()
[![Scenarios](https://img.shields.io/badge/Scenarios-4-green?style=for-the-badge)]()

**Contrabass(OpenStack 기반 CMP) API를 시나리오 단위로 검증하는 Postman 컬렉션**  
사전조건 생성 → 인스턴스·스토리지·네트워크 시나리오 → 자원 정리까지 한 번에 설계했습니다.

[Import 가이드](#-빠른-시작) · [시나리오 상세](#-시나리오-구성) · [Bash 버전으로 업그레이드](#-evolution-bash-자동화)

</div>

---

## 목차

- [이 프로젝트는?](#-이-프로젝트는)
- [왜 Postman으로 만들었나](#-왜-postman으로-만들었나)
- [저장소 구성](#-저장소-구성)
- [빠른 시작](#-빠른-시작)
- [동작 원리](#-동작-원리)
- [환경 변수 가이드](#-환경-변수-가이드)
- [시나리오 구성](#-시나리오-구성)
- [자원 삭제 폴더](#-자원-삭제-폴더)
- [Evolution: Bash 자동화](#-evolution-bash-자동화)
- [문제 해결](#-문제-해결)
- [보안 주의사항](#-보안-주의사항)

---

## 이 프로젝트는?

클라우드 관리 플랫폼(CMP) **Contrabass** 의 REST API를 대상으로, QA/BQA 회귀 테스트를 수행하기 위해 만든 **Postman Collection + Environment** 세트입니다.

| 항목 | 내용 |
|------|------|
| **Collection 이름** | `Contrabass_v2.0` |
| **대상 API** | Contrabass Admin API (`/v1/contrabass/admin` 기준 경로) |
| **요청 수** | 약 **140개** (생성 · 조회 · 삭제 포함) |
| **시나리오** | 4개 + **자원삭제** teardown 폴더 |
| **특징** | Test 스크립트로 응답 ID를 Environment에 저장 → 다음 요청에 자동 연결 |

> 이 저장소에 올라간 JSON은 **포트폴리오·공개용**으로, 실제 내부 도메인·Cookie·UUID는 제거·치환해 두었습니다.  
> 로컬에서 사용할 때는 본인 테스트 환경 값으로 Environment를 채워 주세요.

---

## 왜 Postman으로 만들었나?

초기에는 API 스펙 검증과 **수동 회귀**가 목적이었습니다.

```
  QA 담당자
      │
      ▼
  Postman GUI ──▶ 요청 1개씩 실행
      │
      ▼
  Test Script ──▶ pm.environment.set("S1_networkid", ...)
      │
      ▼
  다음 요청에서 {{S1_networkid}} 참조
```

**장점**

- API 스펙을 빠르게 실험하고, 응답 JSON 구조를 눈으로 확인
- Test 탭에서 상태 코드·JSON 필드 검증을 요청마다 명시
- 비개발자도 GUI로 시나리오 실행 가능

**한계** (이후 Bash 자동화로 해결)

- Cookie 만료 시 수동 재로그인·붙여넣기
- Collection Run 시 실패 지점 이후 수동 재개
- 시나리오 4개 × 삭제까지 **클릭 수·소요 시간**이 큼
- 토큰·ID 체인을 사람이 관리하기 어려움

→ 같은 시나리오를 **Bash + curl + jq** 파이프라인으로 옮긴 것이 [okestro-auto](https://github.com/junehapark11/okestro-auto) 입니다. (아래 [Evolution](#-evolution-bash-자동화) 참고)

---

## 저장소 구성

```
Postman/
├── README.md
├── Contrabass_v2.0.postman_collection.json   # API 요청 + Test/Pre-request 스크립트
├── Contrabass_v2.0.postman_environment.json   # 변수 템플릿 (민감값 비움)
└── .gitignore                                # 로컬 원본(비공개) 제외
```

| 파일 | 설명 |
|------|------|
| **Collection** | 폴더별 시나리오, HTTP 메서드, Body, Tests |
| **Environment** | `domain`, `projectid`, 시나리오별 `S1_*` ~ `S4_*` 변수 |
| **README** | 사용법 및 Bash 버전과의 대응 관계 |

---

## 빠른 시작

### 1. Postman에 가져오기

1. [Postman](https://www.postman.com/downloads/) 실행
2. **Import** → `Contrabass_v2.0.postman_collection.json` 선택
3. **Import** → `Contrabass_v2.0.postman_environment.json` 선택
4. 우측 상단 Environment에서 **Contrabass_v2.0** 선택

### 2. 필수 값 설정

Environment 편집 화면에서 아래를 **본인 환경**에 맞게 입력합니다.

| 변수 | 필수 | 설명 |
|:------|:----:|------|
| `domain` | ✅ | API Base URL (예: `https://<console>/v1/contrabass/admin`) |
| `projectid` | ✅ | 작업 대상 프로젝트 UUID |
| `cookie` | ✅ | 브라우저 DevTools → Network → Request Headers 의 `Cookie` 전체 |
| `imageid` | ✅ | 인스턴스 생성에 쓸 이미지 UUID |
| `providerid` | ⭕ | 공급자 연동 시 |
| `S1_securityGroups` | ✅ | 기본 보안 그룹 UUID (시나리오 1) |

> `cookie`는 Postman Environment 타입을 **secret**으로 두는 것을 권장합니다.

### 3. 시나리오 실행

1. Collection **Contrabass_v2.0** 펼치기
2. **시나리오1번** 폴더 우클릭 → **Run folder**
3. 이후 시나리오 2 → 3 → 4 순서 권장
4. 테스트 종료 후 **자원삭제** 폴더로 생성 리소스 정리

```text
  [시나리오1] ──▶ [시나리오2] ──▶ [시나리오3] ──▶ [시나리오4] ──▶ [자원삭제]
       │               │               │               │              │
   사전조건+          운영/복구        공유볼륨+        LB+Router      teardown
   기본 인스턴스      스냅샷/백업      배치그룹         nginx 2대
```

---

## 동작 원리

### Collection 전역 Pre-request

모든 요청에 공통 헤더를 붙입니다 (민감값은 Environment 참조).

- `x-project-id` ← `{{projectid}}`
- `Cookie` ← `{{cookie}}`

### 요청별 Pre-request (예: 시나리오 1)

동적 리소스 이름을 타임스탬프로 생성합니다.

```javascript
const timestamp = new Date().toISOString().replace(/[-:TZ.]/g, '').slice(0, 14);
pm.environment.set("S1_networkname", `auto-network-${timestamp}`);
```

### Test Script — ID 체인

응답에서 ID를 꺼내 Environment에 저장하고, 다음 요청 URL/Body에서 `{{변수}}` 로 사용합니다.

```javascript
const networkId = jsonData?.data?.id;
pm.environment.set("S1_networkid", networkId);
```

```mermaid
sequenceDiagram
    participant U as User
    participant P as Postman
    participant E as Environment
    participant API as Contrabass API

    U->>P: Run folder (시나리오1)
    P->>API: POST /network/networks
    API-->>P: 201 + network id
    P->>E: set S1_networkid
    P->>API: POST /network/subnets (uses {{S1_networkid}})
    API-->>P: 201 + subnet id
    P->>E: set S1_subnetid
    Note over P,E: 이후 flavor, instance 요청으로 연쇄
```

### 검증 패턴

각 요청 Test 스크립트에서 공통적으로 수행합니다.

| 검증 | 내용 |
|------|------|
| HTTP 상태 | `200`, `201`, `202` 등 성공 코드 |
| JSON 파싱 | `res.json()` 실패 시 즉시 fail |
| 비즈니스 필드 | `data.id`, `data.server.id` 존재 여부 |
| 에러 분기 | `401` 인증, `400` 잘못된 요청, `409` 중복 등 메시지 출력 |

---

## 환경 변수 가이드

### 수동 입력 (실행 전에 사람이 설정)

| Postman 변수 | 용도 |
|--------------|------|
| `domain` | API Base URL |
| `projectid` | 프로젝트 ID |
| `imageid` / `imageid2` | 인스턴스·메타데이터(UEFI)용 이미지 |
| `providerid` | 공급자 ID |
| `cookie` | 세션 인증 |
| `S1_securityGroups` | 인스턴스에 붙일 보안 그룹 |
| `S2_hostname` 등 | 호스트명·백업 스케줄 시각 등 시나리오별 설정 |

### 자동 저장 `(auto)` — Test 스크립트가 채움

| Prefix | 예시 | 설명 |
|--------|------|------|
| `S1_*` | `S1_networkid`, `S1_serverid1` | 시나리오 1: 네트워크·인스턴스·볼륨 타입 |
| `S2_*` | `S2_snapshot_id`, `S2_volume_backup_id` | 시나리오 2: 스냅샷·백업·마이그레이션 |
| `S3_*` | `S3_batchgroupid`, `S3_volumeid` | 시나리오 3: 공유 볼륨·배치 그룹 |
| `S4_*` | `S4_lbid`, `S4_router_id` | 시나리오 4: LB·라우터·nginx 인스턴스 |

이름·타임스탬프 변수(`S1_networkname` 등)는 Pre-request에서 생성하고, ID 변수는 Test에서 저장합니다.

---

## 시나리오 구성

### 시나리오 1번 — 사전조건 + 기본 Compute/Network

**목적:** 테스트에 필요한 기반 리소스를 만들고, DHCP / 수동 IP 두 가지 방식으로 인스턴스를 띄웁니다.

| 단계 | 대표 API | 저장 변수 (예) |
|------|----------|----------------|
| Volume Type / Keypair / Flavor | `POST .../volume-type`, `.../keypairs`, `.../flavors` | `S1_volumetypeid`, `S1_flavorid` |
| Network + Subnet (DHCP) | `POST .../networks`, `.../subnets` | `S1_networkid`, `S1_subnetid` |
| Security Group + Rule | `POST .../security-groups` | `S1_securityGroups` |
| Volume Group Type / Group | Cinder 계열 API | `S1_volumegroupid` |
| Instance (DHCP) | `POST .../servers` | `S1_serverid1` |
| Network + Port (Static) | 추가 네트워크·포트 | `S1_networkid1`, `S1_portid` |
| Instance (Static IP) | `POST .../servers` | `S1_serverid2` |

**검증 포인트:** 네트워크·서브넷·인스턴스 생성 후 상세/목록 조회로 상태 확인

---

### 시나리오 2번 — 운영·복구·백업

**목적:** 인스턴스 라이프사이클(마이그레이션, 무중단), 스냅샷, 볼륨 백업/복원 시나리오

| 영역 | 대표 작업 |
|------|-----------|
| **Nova** | 웹콘솔 확인, Flavor 변경, 마이그레이션, 네트워크 추가 |
| **Snapshot** | 인스턴스 스냅샷 → 스냅샷으로 인스턴스 재생성 |
| **Cinder** | 볼륨 스냅샷 → 스냅샷 기반 인스턴스 생성 |
| **Backup** | 백업 스케줄 생성 → 백업 실행 → 복원 → 볼륨 attach |

**검증 포인트:** 스냅샷/백업 ID가 Environment에 쌓이고, 파생 인스턴스가 `ACTIVE` 상태인지 조회

---

### 시나리오 3번 — 공유 스토리지 · 배치 그룹

**목적:** multi-attach 볼륨, 두 인스턴스 연결, Server Group(배치 그룹) 정책 테스트

| 단계 | 내용 |
|------|------|
| Volume Type (shared) | `multiattach` 등 공유 가능 타입 |
| Volume 생성 + 2대 인스턴스 | 볼륨 연결 확인 |
| Server Group | anti-affinity 등 정책으로 인스턴스 2대 추가 생성 |

---

### 시나리오 4번 — Load Balancer · Router · Nginx

**목적:** L4 로드밸런서 앞단에 nginx 인스턴스 2대, 라우터·서브넷 연동

| 단계 | 내용 |
|------|------|
| nginx Instance × 2 | `S4_instanceid1`, `S4_instanceid2` |
| Load Balancer | 생성 및 리스너·풀 구성 |
| Router | 생성 + 서브넷 인터페이스 연결 |

---

## 자원 삭제 폴더

**`자원삭제`** 폴더는 생성된 리소스를 **의존성 역순**으로 제거합니다.

```text
  인스턴스 / 스냅샷 / 백업
        ↓
  볼륨 / 볼륨그룹 / 볼륨타입
        ↓
  포트 / 라우터 연결 해제 / 라우터
        ↓
  서브넷 / 네트워크
        ↓
  키페어 / Flavor / 보안그룹 / 배치그룹
```

삭제 전·후 **목록 조회(Copy)** 요청으로 실제 삭제 여부를 확인하는 패턴을 사용합니다.

> Bash 버전에서는 `ids.env`에 저장된 ID를 기준으로 `cb_delete_*.sh`가 같은 순서를 자동화합니다.

---

## Evolution: Bash 자동화

Postman **v1** (이 저장소) → Bash **v2** ([okestro-auto](https://github.com/junehapark11/okestro-auto)) 로 발전시킨 대응 관계입니다.

| 구분 | Postman (Before) | Bash (After) |
|------|------------------|--------------|
| **실행** | GUI, 폴더/요청 수동 Run | `main.sh` 메뉴, 서비스별 스크립트 |
| **인증** | Cookie 수동 갱신 | 토큰 데몬 (8분 주기 갱신) |
| **ID 관리** | `pm.environment.set` | `ids.env` + `jq` 파싱 |
| **로그** | Postman Console | `logs/cb_create_*.log` |
| **범위** | Contrabass 4 시나리오 | Contrabass + **BF** + **Ceph SDS+** |
| **모듈 예** | 시나리오1 폴더 | `cb_create_preconditions.sh`, `cb_create_nova.sh` |

```text
  [ Postman v2.0 ]                    [ okestro-auto ]
  Contrabass_v2.0          ──────▶     main.sh
  Environment S1_*~S4_*               common/env.sh + ids.env
  ~140 requests                       curl + jq + try_step
```

**Bash 저장소:** https://github.com/junehapark11/okestro-auto (branch: `juneha-portfolio`)

---

## 문제 해결

| 증상 | 확인할 것 |
|------|-----------|
| **401 Unauthorized** | `cookie` 만료 → 브라우저 재로그인 후 Cookie 재복사 |
| **200인데 데이터 없음** | Collection 설명에 있던 것처럼 Cookie는 유효해도 **세션/프로젝트 불일치** 가능 → `projectid`·`domain` 재확인 |
| **409 Conflict** | 동일 이름 리소스 존재 → Environment의 `*name` 변수 또는 이전 Run 잔여 리소스 |
| **404 on image/network** | `imageid`, `S1_networkid` 등 **이전 단계 ID** 미저장 → 해당 요청 Test 실패 여부 확인 |
| **변수 비어 있음** | Environment가 **Contrabass_v2.0**으로 선택됐는지, Run 순서(시나리오 1부터) 확인 |

---

## 보안 주의사항

- Public repo에는 **실제 Cookie, 내부 URL, 프로젝트 UUID**를 올리지 마세요.
- 이 저장소 JSON은 이미 **샘플 값**으로 치환되어 있습니다.
- 로컬 원본 파일은 `.gitignore`로 Git 추적에서 제외합니다.
- 회사/고객사 인프라 정보가 포함된 Export는 **Private repo** 또는 로컬만 보관하세요.

---

<div align="center">

**Made for QA automation & portfolio**

[Postman Collection (this repo)](https://github.com/junehapark11/Postman) · [Bash toolkit (okestro-auto)](https://github.com/junehapark11/okestro-auto)

</div>
