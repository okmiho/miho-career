# miho-career — 허미호(Miho Heo) 커리어 웹사이트

`https://miho.weenu.com`의 소스 저장소입니다. `index.html` 한 파일에 HTML·CSS·JavaScript가 모두 들어 있는 **정적 단일 페이지**이며, 별도 빌드나 프레임워크가 없습니다. GitHub Pages가 `main` 브랜치 루트(`/`)를 그대로 배포하므로, `main`에 push하면 **1~2분 안에 사이트에 자동 반영**됩니다.

- **Live**: https://miho.weenu.com
- **저장소**: https://github.com/okmiho/miho-career (Public)
- **배포**: GitHub Pages — `main` / `/ (root)`, 커스텀 도메인 `miho.weenu.com` (`CNAME`)
- **화면 구성**: 6개 탭 — `00 Overview` · `01 Ventures` · `02 Timeline` · `03 Research & Talks` · `04 Network` · `05 Teaching`
- **언어**: 우상단 `KR | EN` 전환. 첫 화면은 항상 **Overview** 탭으로 열립니다.

## 파일 구성

| 파일 | 용도 |
|---|---|
| `index.html` | 전체 페이지. 모든 문구, 탭, 스크립트, 이미지 참조가 이 파일 안에 있습니다. |
| `CNAME` | GitHub Pages 커스텀 도메인(`miho.weenu.com`). **절대 삭제·변경하지 마세요.** |
| `*.jpg` | 아래 표의 사진 16장. `index.html`의 `<img src="...">`와 파일명이 대소문자까지 정확히 일치해야 합니다. |
| `weenu-logo.png` | 히어로 미니 명함(v4-C) 왼쪽 위의 위누 로고 — 진한 회색 투명 PNG. |
| `artup-seoul-logo.png` | 히어로 미니 명함(v4-C) 오른쪽 위의 아트업서울 컬러 로고 — 투명 PNG. |
| `Miho-Heo.vcf` | 명함의 `연락처 저장 (.vcf) ↓` / `Save contact (.vcf) ↓` 링크로 내려받는 연락처 카드(vCard 3.0, UTF-8). |
| `Miho-Heo-Card.png` | 확정된 v4-C 명함 이미지(1063×591). 명함의 `명함 이미지 ↓` / `Card image ↓` 링크로 내려받습니다. |
| `README.md` | 이 문서. 사이트 배포에는 쓰이지 않습니다. |

### 이미지 파일 (16장)

| 파일 | 위치(탭) | 용도·캡션 |
|---|---|---|
| `hero-global-impact.jpg` | 상단 히어로 | 'GLOBAL IMPACT' 좌담회 — 벨기에 필리프 국왕 방한, 헤이그라운드 (서울 · 2019.03) |
| `motto-london.jpg` | 00 Overview | 런던 미술관 · "How can art change the world?" (2019) — 모토 섹션 |
| `sk-presentation.jpg` | 01 Ventures · 위누 | SK 최태원 회장 앞 프레젠테이션 |
| `seoul-award.jpg` | 01 Ventures · 위누 | 서울시 환경상 시상식 |
| `cheonggyecheon.jpg` | 01 Ventures · 아트업서울 | 청계천 업사이클링 축제 — 공공미술 설치 |
| `ibk-namdong.jpg` | 01 Ventures · 아트업서울 | IBK 예술로 — 남동공단 프로젝트 |
| `artup-gwanghwamun.jpg` | 01 Ventures · 아트업서울 | 아트업페스티벌 광화문광장 — 100인의 작가 |
| `studio.jpg` | 01 Ventures · 아트업서울 | 아트업서울 성동 × 미네르바 대학 — 스튜디오 비평 |
| `artup-festival-ddp.jpg` | 01 Ventures · 아트업서울 | 아트업페스티벌 DDP — 제4회 〈플라스틱 원더랜드〉 |
| `artup-workshop-seongdong.jpg` | 01 Ventures · 아트업서울 | 아트업서울 성동 × 주한영국문화원 — 댄 보이든 초청 워크숍 |
| `ungc-2018.jpg` | 03 Research & Talks | UN Global Compact 제4회 Youth CSR Conference — 연세대 백주년기념관 |
| `shanghai-forum-talk.jpg` | 03 Research & Talks | Shanghai Forum — 단독 발표 (푸단대, 2019.05) |
| `shanghai-forum-panel.jpg` | 03 Research & Talks | Shanghai Forum — 국제 패널 토의 (푸단대, 2019.05) |
| `artron-weenu.jpg` | 03 Research & Talks | Weenu × Tencent ISUX — 아트론(雅昌) 방문 |
| `art-entrepreneur-lecture.jpg` | 05 Teaching | 아트프레너 10차시 과정(KOTRA) — Art + Entrepreneur |
| `minerva.jpg` | (미참조) | 2018 ArtUp Day with Minerva School — 아트업서울 성동. 현재 `index.html`에서 참조하지 않아 사이트에는 표시되지 않음. 삭제하지 말고 보존합니다. |

## 수정·배포 방법

### ① GitHub 웹에서 바로 수정

1. 저장소에서 `index.html`을 열고 우상단 연필 아이콘(**Edit this file**) 클릭
2. 내용을 고친 뒤 **Commit changes…** → 커밋 메시지 입력
3. **Commit directly to the `main` branch** 선택 → **Commit changes**
4. 1~2분 뒤 https://miho.weenu.com 새로고침 (이전 화면이 남으면 강력 새로고침)

### ② 로컬 또는 다른 AI 에이전트

```bash
git clone https://github.com/okmiho/miho-career.git
cd miho-career
# index.html (또는 이미지) 수정
git add index.html
git commit -m "Describe the change"
git push origin main
```

### 구조 메모

- 탭은 `<button class="tab" data-page="...">`와 `<article class="panel" id="panel-...">`가 짝을 이루고, 스크립트의 `order` 배열이 탭 순서와 이전/다음(pager) 버튼을 정합니다.
- 모든 문구는 `<span data-l="ko">한국어</span><span data-l="en">English</span>` 쌍으로 들어 있고, `<html data-lang="ko|en">` 값에 따라 한쪽만 보입니다.
- 첫 화면 고정은 스크립트의 `show('overview', { scroll: false })` 호출과 `pageshow` 이벤트 처리로 되어 있습니다(탭 상태 저장 안 함).

## 확정된 표기·콘텐츠 원칙

1. **공개 경력 표기는 `㈜위누 (2007–현재)`로 통일** — 다른 법인명을 별도로 추가하거나 분리 표기하지 않습니다. 영문은 `Weenu Inc. (2007–present)`.
2. **한국문화예술위원회(2021) 기초연구** — `연구책임자`가 아니라 **`주관기관 ㈜위누 대표·원격 총괄`** 표기를 유지합니다(KR/EN 동일). 문서상 연구책임자는 사내 담당자로 별도 기재합니다.
3. **검증되지 않은 과장·숫자·직함 금지** — 근거 없는 수상·발표·연구책임·전액 장학금 등의 표현이나 출처 없는 숫자를 임의로 추가하지 않습니다. 숫자는 현재 표기된 값(24+, 2,200+, 165+, 6 yrs 등)처럼 근거가 확인된 것만 씁니다.
4. **KR/EN 동시 수정** — 한쪽 언어만 고치면 언어 전환 시 문구가 어긋나므로, 수정할 때는 항상 `ko`/`en` 두 문장을 함께 맞춥니다.
5. **기본 랜딩 탭은 `Overview` 유지** — 방문 시 항상 Overview가 먼저 열리도록 유지하고, 탭 상태 저장 기능을 다시 넣지 않습니다.
6. **`Teaching` 탭은 범용 구성 유지** — 특정 학교·기관 지원 전용으로 바꾸지 않습니다.

## 푸시 전 빠른 체크리스트

- [ ] `CNAME` 파일이 그대로인가 (`miho.weenu.com`, 삭제·수정 금지)
- [ ] 이미지 파일명·경로가 `index.html`의 `src`와 일치하는가 (대소문자 포함, 새 이미지도 저장소 루트에 추가)
- [ ] KR/EN 문구를 함께 반영했는가
- [ ] 모바일·데스크톱 레이아웃이 깨지지 않는가 (브라우저에서 두 폭 모두 확인)
- [ ] 공개 저장소이므로 새 개인 연락처·내부 메모·비밀번호·토큰을 넣지 않았는가
