# AFLOW COMPANY · 3D 가상 사옥 회사소개서 (`aflow-3d`)

주식회사 에이플로우컴퍼니(AFLOW COMPANY)의 기존 회사소개서(PDF)를 중심으로, 딥블루/화이트/테크 톤의 **3D 가상 사옥(AFLOW TOWER)**과 **1분 핵심 요약(빠르게 보기)** 듀얼 모드로 리뉴얼한 정적 웹 애플리케이션입니다.

별도의 빌드 과정(Node.js 등) 없이 폴더 그대로 배포해 고객사·영업 대상에게 URL로 즉시 공유할 수 있습니다.

---

## 1. 고객사 공유용 URL 배포 방법 (가장 쉬운 3가지)

### 방법 A. Netlify Drop (회원가입만으로 30초 만에 URL 발급 — 가장 간편)
1. https://app.netlify.com/drop 에 접속합니다.
2. 이 `aflow-3d` 폴더 전체를 브라우저 화면에 드래그 앤 드롭합니다.
3. 즉시 `https://xxxx.netlify.app` 형태의 공유 URL이 생성됩니다. (사이트 설정에서 `aflow-company.netlify.app` 등으로 변경 가능)

### 방법 B. Vercel (권장 — 레퍼런스와 동일한 플랫폼, 빠른 국내 속도)
1. `aflow-3d` 폴더를 GitHub 저장소에 올린 뒤, https://vercel.com 에서 Import 하거나
2. Node.js 설치 후 `aflow-3d` 폴더에서 `npx vercel --prod` 한 줄 실행 시 즉시 URL이 발급됩니다. (`vercel.json` 캐시 설정 포함)

### 방법 C. Cloudflare Pages
1. Cloudflare 대시보드 → Workers & Pages → Create → Pages → **Direct Upload** 선택
2. `aflow-3d` 폴더를 업로드하면 무료 글로벌 CDN URL(`*.pages.dev`)이 즉시 생성됩니다.

---

## 2. 로컬 PC에서 미리보기 실행

`index.html`은 ES Module(`import`)을 사용하므로 파일 더블클릭(`file://`) 대신 로컬 웹 서버로 열어야 합니다.
PowerShell에서 아래 스크립트를 실행하세요:

```powershell
cd aflow-3d
.\preview.ps1
```

실행 후 브라우저에서 `http://localhost:8080` 으로 접속하면 됩니다.

---

## 3. 사옥 층별 구성 (PDF 목차 기반)
- **외부 광장**: 성수동 모던 테크 사옥 외관, 자동 유리문, `AFLOW COMPANY` 대형 간판 & 토템 사인
- **1F 로비 · 회사소개**: AI 컨시어지 `FLOW` NPC, 3D 매출 성장 막대 그래프(`25억 → 50억 → 160억 → 2026 목표 500억`), 회사 개요·비전 보드, 조직도(A to Z), 실시간 3면 거울 엘리베이터
- **2F 핵심역량 · 파트너사**: 4대 핵심역량(상품기획·마케팅·3PL물류·CS), 공식 파트너사 6곳(이랜드·동광·꼬망스·JC패밀리·농협안심축산·룸나인), 패션/식품 브랜드 포트폴리오, 30+ 제휴 플랫폼
- **3F 성공사례 · 어워즈 홀**: 중앙 11번가 2025 고객 최다 PICK 감사패 쇼케이스, 6대 브랜드 성공사례(게스키즈·뉴발란스키즈·NFL·르까프·설악추어탕·하늘돼지), 라이브 스튜디오 카메라(1인칭 REC 뷰파인더)
- **4F AI 엔진 · 2026 계획**: AI 비주얼 엔진 화보 갤러리, 인터랙티브 스마트 3PL 물류 컨베이어 시뮬레이션, 2026년 500억 사업계획 4대 전략, AI 어시스턴트 `A-I` NPC
- **R 스카이 라운지 · 협업제안**: 성수동 루프탑 라운지, 전망 망원경, 본사 주소/URL 원클릭 복사 및 제휴 제안서 작성 모달 (+ 축하 폭죽 효과)
