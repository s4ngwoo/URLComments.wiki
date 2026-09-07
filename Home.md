# 💬 Welcome to the URLComments Wiki!

> **URLComments**는 사용자가 방문하는 **인터넷의 모든 웹페이지(정규화된 URL)에서 댓글을 남기고 자유롭게 소통**할 수 있도록 돕는 프라이버시 중심의 Chrome 브라우저 확장 프로그램입니다.  
> *A privacy-first Chrome Extension that turns the entire web into an open discussion forum.*

---

## 🧭 Navigation & Documentation (문서 바로가기)

프로젝트와 관련된 상세 기술 문서들은 저장소의 `docs/` 디렉터리와 아래 링크에서 확인하실 수 있습니다:

* **[Architecture Guide](https://github.com/s4ngwoo/URLComments/blob/main/docs/ARCHITECTURE.md)**: Manifest V3 서비스 워커, 팝업/사이드 패널, SPA 감지 및 Supabase 연동 구조
* **[Supabase Migration Guide](https://github.com/s4ngwoo/URLComments/blob/main/docs/SUPABASE_MIGRATION_GUIDE.md)**: DB 스키마, RLS(Row Level Security) 정책, 마이그레이션 실행 절차
* **[Manual Test Cases](https://github.com/s4ngwoo/URLComments/blob/main/docs/SUPABASE_MANUAL_TESTS.md)**: 핵심 기능(인증, 댓글, 1-depth 대댓글, 투표, 신고 등) 수동 테스트 체크리스트
* **[Contributing Guidelines](https://github.com/s4ngwoo/URLComments/blob/main/docs/CONTRIBUTING.md)**: 로컬 개발 환경 설정, 코딩 컨벤션, PR 가이드라인
* **[Internationalization (i18n)](https://github.com/s4ngwoo/URLComments/blob/main/docs/I18N_PLAN.md)**: 5개 국어(한국어, 영어, 일본어, 중국어, 스페인어) 지원 구조

---

## ⚡ Quick Start (빠른 설치 및 사용법)

### 1. 일반 사용자 (Extension 설치)
1. **[Latest Release](https://github.com/s4ngwoo/URLComments/releases/latest)** 페이지에서 `URLComments.zip`을 다운로드하고 압축을 풉니다.
2. Chrome 주소창에 `chrome://extensions`를 입력하고 우측 상단 **개발자 모드(Developer mode)**를 켭니다.
3. **[압축해제된 확장 프로그램을 로드합니다]**를 클릭하여 압축 푼 폴더를 선택합니다.
4. 브라우저 툴바에서 URLComments 아이콘을 핀으로 고정하고 웹서핑 중 사이드 패널을 열어 자유롭게 댓글을 남겨보세요!

### 2. 개발자 (로컬 환경 빌드)
```bash
# 1. 저장소 복제
git clone https://github.com/s4ngwoo/URLComments.git
cd URLComments

# 2. 의존성 설치
npm install

# 3. 설정 템플릿 복사
cp lib/config.example.js lib/config.js

# 4. 단위 테스트 실행
npm test
```

---

## 🗺️ Project Roadmap (개발 로드맵 & 마일스톤)

### ✅ Phase 1: Core Foundation (Completed)
- [x] Chrome Manifest V3 기반 아키텍처 및 Side Panel UI 구축
- [x] URL 정규화(Normalization) 엔진 및 SPA(단일 페이지 앱) 실시간 감지
- [x] Supabase 기반 Google OAuth 2.0 안전한 인증 (WebAuthFlow 위임)
- [x] 댓글 작성, 1-depth 대댓글, 실시간 글자 수 카운팅
- [x] 좋아요/싫어요 투표 및 비동기 캐시 카운트 집계
- [x] 제로 트러스트(Zero-Trust) 기반 소프트 삭제(Soft Delete) 및 악성 댓글 신고(Report)
- [x] 5개 국어(ko, en, ja, zh, es) 다국어 지원 체계 완성

### 🚧 Phase 2: User Experience & Community (In Progress)
- [ ] 내 댓글 모아보기 필터링 고도화 (시간순/좋아요순 정렬)
- [ ] 관리자 모더레이션 패널 (신고 누적 댓글 블라인드 및 악성 유저 차단 대시보드)
- [ ] 프로필 뱃지 및 활동성 지표 커스텀 기능

### 🔮 Phase 3: Future & Monetization (Planned)
- [ ] 커스텀 아바타 및 프리미엄 테마 시스템
- [ ] 도메인별/주제별 트렌딩 URL 큐레이션 탐색 기능
- [ ] Chrome 웹 스토어 정식 등록 및 자동 업데이트 배포

---

## 🛡️ Security & Privacy Philosophy

URLComments는 사용자의 프라이버시를 최우선으로 생각합니다:
1. **Zero-Trust Security**: 클라이언트의 조작에 의존하지 않고, 데이터베이스 RLS와 보안 RPC 함수를 통해 권한을 서버 레벨에서 강제합니다.
2. **최소 권한 원칙**: 브라우저 방문 기록 전체를 추적하지 않으며, 사용자가 명시적으로 확장 프로그램을 열어본 현재 활성 탭의 정규화된 URL만 활용합니다.
3. **오픈소스 투명성**: 모든 소스 코드와 데이터베이스 스키마는 100% 공개되어 누구나 감사(Audit)할 수 있습니다.

---

💬 **질문이나 버그 제보, 새로운 아이디어가 있으신가요?**  
언제든지 **[GitHub Issues](https://github.com/s4ngwoo/URLComments/issues)**에 글을 남겨주세요!
```