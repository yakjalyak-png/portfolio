# 프로젝트 규칙 (Rules)

## 🎯 핵심: Quasar Framework + 프론트엔드만

- **Quasar Framework 필수** (Vue 3, JavaScript)
- **백엔드 연동 없음** (localStorage 또는 목업 데이터만)
- **TypeScript 사용 안 함**

---

## 📝 코드 작성 규칙 (바이브 코딩)

### 1. 코드는 짧고 간단하게

- 코드 줄 수를 최소로 유지
- 복잡한 로직 피하기
- 초보자도 이해 가능한 수준
- 이해를 돕는 약간의 주석은 괜찮음

### 2. Quasar 컴포넌트 우선 사용

- q-card, q-btn 등 Quasar 컴포넌트 적극 활용
- Interactive 요소도 Quasar 컴포넌트 사용 (q-carousel, q-intersection 등)
- q-notify, q-dialog 등 Quasar 내장 기능 사용 (quasar.config에서 활성화 필요)
- 불필요한 div 중첩 금지: Quasar 컴포넌트에 직접 클래스 추가

```vue
<!-- ❌ 잘못된 예: 불필요한 div 중첩 -->
<q-card>
  <q-card-section>
    <div class="text-h4">카드 제목</div>
  </q-card-section>
</q-card>

<!-- ✅ 좋은 예: Quasar 컴포넌트에 직접 클래스 -->
<q-card>
  <q-card-section class="text-h4">
    카드 제목
  </q-card-section>
</q-card>
```

### 3. Quasar 유틸리티 클래스 활용

⚠️ **주의: Tailwind CSS 아닙니다! Quasar 고유 클래스입니다.**

**✅ 자주 사용하는 Quasar 유틸리티:**

- `q-pa-md` (padding all medium)
- `q-ma-md` (margin all medium)
- `q-mt-lg` (margin top large)
- `q-gutter-md` (자식 요소 간격)
- `row`, `col` (flexbox 레이아웃)
- `text-center`, `text-h4` (텍스트 스타일)

**❌ Tailwind 클래스 사용 금지:**

- `p-4`, `m-2`, `mt-4` (X)

### 4. 별도 CSS 최소화

**우선순위:**

1. Quasar 유틸리티 클래스 (최우선)
2. 인라인 스타일 (간단한 경우)
3. `<style scoped>` (꼭 필요한 경우만)

### 5. UI 지침

- Quasar 디자인 시스템 준수
- Quasar color 팔레트 사용 (primary, secondary, blue-3 등)
- Quasar 아이콘 사용 (Material Icons)
- 반응형 디자인 (Quasar 그리드 시스템 활용)
- badge, chip, tooltip 등 Quasar 컴포넌트 적극 활용

---

## 🤖 AI 작업 지침 (필수)

**AI는 반드시:**

1. Quasar Framework만 사용
2. 코드를 최대한 짧게 (줄 수 최소화)
3. Quasar 컴포넌트에 직접 클래스 추가 (div 중첩 X)
4. Quasar 유틸리티 클래스 우선 사용
5. JavaScript만 (TypeScript X)
6. 백엔드 연동 없음 (localStorage/목업 데이터만)
7. 초보자가 이해 가능한 수준
