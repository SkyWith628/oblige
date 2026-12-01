# OBLIGE

[![CI](https://github.com/SkyWith628/oblige/actions/workflows/ci.yml/badge.svg)](https://github.com/SkyWith628/oblige/actions/workflows/ci.yml)

화장품 공병을 사진으로 찍어 올리면 YOLO가 종류와 개수를 세고, 서버가 포인트를 지급하는 비건 화장품 쇼핑몰입니다.

| 메인 페이지 | 공병 반납 신청 |
| --- | --- |
| ![메인 페이지](docs/images/screenshot-home.png) | ![공병 반납 신청](docs/images/screenshot-return.png) |

## Overview

화장품 공병 반납은 보통 매장 직원이 눈으로 개수를 세고 손으로 포인트를 줍니다. 느리고, 부정 적립을 막기 어렵습니다. OBLIGE는 개수 확인을 비전 모델에 맡기고, 포인트와 재고 계산은 서버 트랜잭션으로만 하게 했습니다. "돈은 결정적 코드로, 판단은 AI로"가 이 프로젝트의 경계입니다.

| | |
| --- | --- |
| 기간 | 2026.05 ~ 06 |
| 팀 | 2026 글로컬 프로젝트 팀, 개발은 단독 담당 |
| 결과 | 거래 통합 검증 22개 CI 통과, YOLOv8 공병 인식 PoC, 웹·API·iOS 모노레포 |

## Features

- **쇼핑**: 비건 화장품 목록, 장바구니, 주문. 가격과 재고는 서버가 다시 확정합니다.
- **공병 반납**: 사진을 올리면 YOLO가 5종(토너, 앰플, 크림, 선크림, 에센스)과 개수를 판정하고, 수량과 반납 방법을 골라 신청합니다.
- **포인트와 등급**: 반납 개수에 따라 Seed → Leaf → Tree → Forest로 올라가며 적립률과 리필 혜택이 늘어납니다.
- **반납 어시스턴트**: LLM이 공병 인식, 등급 조회, 반납 신청을 도구로 호출해 대화로 반납을 돕습니다.
- **관리자**: 누적 반납, 회원 수, 발행 포인트, 검수 대기와 최근 반납 신청을 봅니다.

## Tech Stack

| 영역 | 사용 기술 |
| --- | --- |
| Frontend | Next.js 16 (App Router, BFF), TypeScript |
| Mobile | iOS (Swift) |
| Backend | FastAPI (Python 3.12), SQLAlchemy, JWT + bcrypt |
| DB | PostgreSQL 16 |
| AI | Ultralytics YOLOv8n (GPU 학습, CPU 서빙), tool-use LLM (현재 Gemini 2.5 Flash) |
| Infra | Docker Compose, GitHub Actions |

## Getting Started

```bash
docker compose up -d --build
# web     → http://localhost:3000
# api     → http://localhost:8000/docs
# adminer → http://localhost:8080
```

공병 인식(`/api/ai/*`)에는 `ultralytics`와 학습한 가중치(`best.pt`)가, 반납 어시스턴트에는 `.env`의 `GOOGLE_API_KEY`가 필요합니다. 없으면 그 기능만 503을 돌려주고 나머지는 동작합니다. 거래 검증만 따로 돌리려면 PostgreSQL에 스키마를 넣고 실행합니다.

```bash
psql -d oblige -f db/schema.sql && psql -d oblige -f db/seed.sql
cd api && pip install -r requirements.txt httpx
DATABASE_URL=postgresql+psycopg://<user>:<pw>@localhost:5432/oblige PYTHONPATH=. python scripts/verify_phase4.py   # 22/22 통과
```

YOLO 학습과 배포는 [ai/README.md](ai/README.md), [docs/DEPLOY.md](docs/DEPLOY.md)에 있습니다.

## Architecture

```mermaid
flowchart TD
    iOS["iOS (Swift)<br/>사진 업로드"] --> WEB
    USER["Web 사용자"] --> WEB
    WEB["web: Next.js BFF<br/>httpOnly 쿠키"] --> API
    API["api: FastAPI<br/>주문 · 반납 · 포인트 · 관리자"] --> DB[("PostgreSQL 16<br/>주문 · 포인트 원장 · 재고 원장")]
    API --> YOLO["YOLOv8 추론<br/>CPU"]
    API --> AGENT["반납 어시스턴트<br/>LLM tool use"]
    AGENT -. detect_bottle .-> YOLO
    AGENT -. get_membership_status / create_return .-> API
    GPU["로컬 GPU<br/>YOLO 학습"] -. best.pt .-> YOLO
```

반납 흐름은 `사진 업로드 → YOLO 추론 → 종류·개수 판정 → 한 트랜잭션으로 포인트 지급(멱등 키로 중복 차단) → 등급 재계산`입니다. 자세한 설계는 [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md), 거래 규칙은 [docs/database-management-design.md](docs/database-management-design.md)에 있습니다.

## Design Decisions

**1. 포인트와 재고는 원장에 쌓고, 잔액 컬럼은 캐시로만 씁니다.**
`total_point`나 `stock` 컬럼 하나만 있으면 값이 왜 그렇게 됐는지 추적할 수 없습니다. 모든 변동을 `point_transactions`, `inventory_transactions`에 추가만 하는 원장으로 남기고, 잔액은 조회용으로 따로 둡니다. 지급과 주문은 한 트랜잭션 안에서 행을 `SELECT FOR UPDATE`로 잠그고, 같은 요청이 두 번 와도 멱등 키로 한 번만 처리합니다. 쓰기마다 원장과 캐시를 함께 갱신해야 하는 부담이 생겼습니다.

**2. 브라우저는 토큰을 들지 않습니다.**
브라우저가 JWT를 localStorage에 들고 API를 직접 부르면 XSS 한 번에 토큰이 나갑니다. 웹은 Next.js 서버를 거치게 하고(BFF), JWT는 httpOnly 쿠키에 두고 서버에서 Bearer로 바꿔 API를 부릅니다. 요청이 한 단계 더 거치는 대신 클라이언트 코드에는 토큰이 없습니다.

**3. LLM은 갈아 끼울 수 있게 도구와 호출부를 나눴습니다.**
처음에는 Claude tool use로 설계했지만 사정상 Gemini로 바꿔야 했습니다. 도구(`detect_bottle`, `get_membership_status`, `create_return`)와 실행부는 그대로 두고, LLM을 부르는 부분만 `services/agent.py` 한 곳에서 바꿨습니다. 키가 없으면 어시스턴트만 503으로 꺼지고 쇼핑과 반납은 동작합니다.

## Evaluation

YOLOv8n 공병 인식은 아직 PoC 수준입니다. 운영 기준으로 잡은 mAP@50 0.6에 못 미칩니다.

| 항목 | 값 |
| --- | --- |
| 데이터셋 | train 854장 / val 239장, 5개 클래스 |
| mAP@50 | 약 0.23 |
| Precision / Recall | 약 0.97 / 약 0.20 |
| 학습 | yolov8n, 100 epochs(patience 20), imgsz 640, seed 고정 |

정밀도는 높고 재현율이 낮습니다. 모델이 확실할 때만 잡고 많은 공병을 놓치는 상태라, 반납 신청은 관리자가 검수 상태를 바꿔야 포인트가 지급됩니다. 데이터가 부족한 것이 주원인이라 증강과 클래스 재정의 후 다시 학습할 계획입니다.

## Testing

- `api/scripts/verify_phase4.py`: 실제 PostgreSQL 위에서 주문, 재고 차감, 반납 승인, 포인트 지급, 중복 요청, 권한(403)을 검사하는 22개 시나리오. GitHub Actions가 push마다 PostgreSQL 컨테이너를 띄워 돌립니다.

## Documentation

- [아키텍처](docs/ARCHITECTURE.md) · [DB·거래 규칙](docs/database-management-design.md) · [배포](docs/DEPLOY.md) · [YOLO 학습](ai/README.md)

## License

[MIT](LICENSE)
