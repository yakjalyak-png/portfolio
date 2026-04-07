# 태스크 리스트: 이선민 교수 포트폴리오 웹사이트

> **참고 PRD:** `tasks/prd-portfolio.md`
> **작성일:** 2026-04-07

---

### 수정하거나 만들어야 할 파일들

- `quasar.config.js` — Notify 플러그인 활성화
- `src/layouts/MainLayout.vue` — 불필요한 기본 코드 제거, 심플한 헤더/푸터만 남기기
- `src/pages/IndexPage.vue` — 포트폴리오 메인 페이지 (모든 섹션 구현)
- `src/css/app.scss` — hover 트랜지션, fade-in 애니메이션 등 꼭 필요한 CSS만 추가

---

## 할 일 목록

- [x] 1.0 프로젝트 기반 설정
  - [x] 1.1 `quasar.config.js` 열어서 `plugins` 배열에 `'Notify'` 추가
  - [x] 1.2 `src/layouts/MainLayout.vue`에서 기본 템플릿 코드(drawer, links 등) 제거하고, `q-layout` + `q-page-container`만 남기기
  - [x] 1.3 `src/pages/IndexPage.vue`의 기본 내용 비우고 빈 `q-page` 골격만 남기기

- [x] 2.0 Hero 섹션 구현
  - [x] 2.1 `IndexPage.vue`에 Hero 섹션 마크업 작성 (이름 `이선민`, 소속, 직책 텍스트 배치)
  - [x] 2.2 ORCID 링크를 `q-btn` (outline, icon: `open_in_new`)으로 구현, `href` 외부 링크 연결
  - [x] 2.3 타이핑 애니메이션 데이터 배열 정의 (`['Clinical Pharmacy', 'Polypharmacy', 'Patient-Reported Outcomes', 'Adherence', 'Simulation-based Training']`)
  - [x] 2.4 `onMounted`에서 `setInterval`로 한 글자씩 추가→완성 후 한 글자씩 삭제→다음 키워드 loop 로직 구현
  - [x] 2.5 커서(`|`) 깜빡임을 CSS `@keyframes blink`로 구현 (`app.scss`에 추가)
  - [x] 2.6 `onMounted`에서 Quasar `Notify`로 환영 토스트 호출 (position: `bottom-right`, timeout: `3000`)

- [x] 3.0 학력 & 경력 섹션 구현
  - [x] 3.1 학력 데이터 배열 정의 (학사: 경희대 한약학·약학, 석·박사통합: 연세대 제약의료 규제과학과)
  - [x] 3.2 `q-timeline` + `q-timeline-entry`로 학력 섹션 렌더링 (icon: `school`, color: `blue-9`)
  - [x] 3.3 경력 데이터 배열 정의 (7개 항목: 지역약국 약국장, 길병원, 인하대병원, 노인약료, 영양약료, 편집위원 등)
  - [x] 3.4 `q-timeline` + `q-timeline-entry`로 경력 섹션 렌더링 (icon: `work`, color: `blue-7`)

- [x] 4.0 관심 분야 & 지도 프로젝트 섹션 구현
  - [x] 4.1 관심 분야 키워드 5개 배열 정의
  - [x] 4.2 `v-for`로 `q-chip` 렌더링 (color: `indigo-2`, text-color: `indigo-9`, icon: `science`)
  - [x] 4.3 지도 학생 프로젝트 데이터 배열 정의 (캡스톤 1건, 연구심화 1건 — 연도·학생·제목 포함)
  - [x] 4.4 `q-carousel`(autoplay, arrows, navigation) + `q-carousel-slide`로 프로젝트 카드 렌더링
  - [x] 4.5 각 슬라이드 안에 `q-card`로 연도 badge + 학생 이름 + 프로젝트 제목 표시

- [x] 5.0 인터랙션 — 스크롤 Fade-in & Hover 효과
  - [x] 5.1 `app.scss`에 `.fade-up` 클래스 정의 (초기 opacity: 0, translateY: 30px)
        → `q-intersection transition="slide-up" once` 내장 기능으로 대체
  - [x] 5.2 `.fade-up.visible` 클래스 정의 (opacity: 1, translateY: 0, transition 0.6s)
        → Quasar 내장 transition으로 대체
  - [x] 5.3 각 섹션 래퍼에 `q-intersection` 적용, `@visibility` 이벤트로 `.visible` 클래스 토글
        → 모든 섹션에 `q-intersection transition="slide-up" once` 적용 완료
  - [x] 5.4 `app.scss`에 `.hover-lift` 클래스 정의 (`transition: transform 0.2s`, hover 시 `translateY(-6px)`)
  - [x] 5.5 경력 timeline 카드와 프로젝트 carousel 카드에 `.hover-lift` 클래스 추가
  - [x] 5.6 `q-chip` hover 색상 강조를 인라인 스타일 또는 scoped CSS로 처리
