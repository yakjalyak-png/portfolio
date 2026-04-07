<template>
  <q-page>
    <!-- ===== Hero 섹션 ===== -->
    <section class="hero-section text-center q-py-xl bg-blue-9">
      <div class="q-pa-md q-pa-lg-xl">
        <p class="text-blue-2 text-subtitle1 q-mb-xs">순천대학교 약학대학 임상약학</p>
        <h1 class="text-white q-my-sm" :class="$q.screen.lt.sm ? 'text-h4' : 'text-h3'" style="font-weight: 700">이선민 교수</h1>

        <!-- 타이핑 애니메이션 영역 -->
        <div class="text-h6 q-mt-md" style="min-height: 2em">
          <span class="text-light-blue-3">{{ typedText }}</span>
          <span class="cursor text-light-blue-3">|</span>
        </div>

        <!-- ORCID 링크 버튼 -->
        <q-btn
          outline
          color="white"
          icon="open_in_new"
          label="ORCID Profile"
          class="q-mt-lg"
          href="https://orcid.org/0000-0002-0528-5098"
          target="_blank"
          rel="noopener noreferrer"
        />
      </div>
    </section>

    <!-- ===== 학력 섹션 ===== -->
    <q-intersection transition="slide-up" once>
      <section class="q-pa-md q-pa-lg-xl">
        <div class="text-h5 text-blue-9 text-center q-mb-lg">
          <q-icon name="school" size="sm" class="q-mr-sm" />학력
        </div>
        <q-timeline
          color="blue-9"
          :layout="$q.screen.lt.sm ? 'dense' : 'comfortable'"
          side="right"
          class="q-mx-auto"
          style="max-width: 600px"
        >
          <q-timeline-entry
            v-for="edu in educations"
            :key="edu.school"
            :title="edu.school"
            :subtitle="edu.degree"
            :body="edu.major"
            icon="school"
            color="blue-9"
          />
        </q-timeline>
      </section>
    </q-intersection>

    <!-- ===== 경력 섹션 ===== -->
    <q-intersection transition="slide-up" once>
      <section class="q-pa-md q-pa-lg-xl bg-blue-grey-1">
        <div class="text-h5 text-blue-9 text-center q-mb-lg">
          <q-icon name="work" size="sm" class="q-mr-sm" />주요 경력
        </div>
        <q-timeline
          color="blue-7"
          :layout="$q.screen.lt.sm ? 'dense' : 'comfortable'"
          side="right"
          class="q-mx-auto"
          style="max-width: 600px"
        >
          <q-timeline-entry
            v-for="career in careers"
            :key="career.title"
            :title="career.title"
            :subtitle="career.sub"
            icon="work"
            color="blue-7"
          />
        </q-timeline>
      </section>
    </q-intersection>

    <!-- ===== 관심 분야 섹션 ===== -->
    <q-intersection transition="slide-up" once>
      <section class="q-pa-md q-pa-lg-xl text-center">
        <div class="text-h5 text-blue-9 q-mb-lg">
          <q-icon name="science" size="sm" class="q-mr-sm" />관심 분야
        </div>
        <div class="row justify-center q-gutter-md">
          <q-chip
            v-for="kw in interests"
            :key="kw"
            color="indigo-2"
            text-color="indigo-9"
            icon="science"
            size="lg"
            class="interest-chip"
            >{{ kw }}</q-chip
          >
        </div>
      </section>
    </q-intersection>

    <!-- ===== 지도 학생 프로젝트 섹션 ===== -->
    <q-intersection transition="slide-up" once>
      <section class="q-pa-md q-pa-lg-xl bg-blue-grey-1">
        <div class="text-h5 text-blue-9 text-center q-mb-lg">
          <q-icon name="menu_book" size="sm" class="q-mr-sm" />지도 학생 프로젝트
        </div>
        <q-carousel
          v-model="slide"
          animated
          arrows
          navigation
          autoplay
          color="blue-9"
          class="q-mx-auto rounded-borders"
          :style="{ maxWidth: $q.screen.lt.sm ? '100%' : '700px', minHeight: '220px' }"
        >
          <q-carousel-slide
            v-for="(proj, i) in projects"
            :key="proj.title"
            :name="i"
            class="flex flex-center"
          >
            <q-card flat class="hover-lift full-width q-pa-md" style="max-width: 600px">
              <q-card-section class="row items-center q-pb-xs">
                <q-badge color="blue-9" :label="proj.year" class="q-mr-sm text-subtitle2" />
                <span class="text-blue-7 text-subtitle2">{{ proj.type }}</span>
              </q-card-section>
              <q-card-section class="text-body1 text-weight-medium">
                {{ proj.title }}
              </q-card-section>
              <q-card-section class="text-caption text-blue-grey-6 q-pt-none">
                지도 학생: {{ proj.students }}
              </q-card-section>
            </q-card>
          </q-carousel-slide>
        </q-carousel>
      </section>
    </q-intersection>
  </q-page>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import { useQuasar } from 'quasar'

const $q = useQuasar()

// ── 학력 데이터 ──
const educations = [
  { school: '경희대학교', degree: '학사', major: '한약학과 · 약학과' },
  { school: '연세대학교', degree: '석·박사 통합', major: '제약의료 규제과학과 (임상의약학)' },
]

// ── 경력 데이터 ──
const careers = [
  { title: '지역약국 약국장', sub: '약국 임상 실무' },
  { title: '가천대학교길병원', sub: '병동·외래 약국' },
  { title: '인하대학교병원', sub: '임상약제 지원파트' },
  { title: '노인약료 전문약사', sub: '전문약사 자격' },
  { title: '영양약료 전문약사', sub: '전문약사 자격' },
  { title: '한국병원약사회 편집위원', sub: '학회 활동' },
  { title: '순천대학교 약학대학', sub: '임상약학 교수 (현직)' },
]

// ── 관심 분야 데이터 ──
const interests = [
  'Pharmacist Intervention',
  'Polypharmacy',
  'Patient-Reported Outcomes',
  'Adherence',
  'Simulation-based Training',
]

// ── 지도 학생 프로젝트 데이터 ──
const slide = ref(0)
const projects = [
  {
    year: '2024',
    type: '캡스톤',
    title:
      'A Scoping Review of International Guidelines for Deprescribing Cholinesterase Inhibitors in Dementia: The Necessity of Developing Korean-Specific Guidelines',
    students: '이인서',
  },
  {
    year: '2024',
    type: '연구심화',
    title:
      'Development and application of a Patient-Reported Outcome Measurement for Medication Therapy Management services',
    students: '최홍주 · 신하린',
  },
]

// ── 타이핑 애니메이션 ──
const keywords = [
  'Clinical Pharmacy',
  'Polypharmacy',
  'Patient-Reported Outcomes',
  'Adherence',
  'Simulation-based Training',
]
const typedText = ref('')
let kwIndex = 0 // 현재 키워드 인덱스
let charIndex = 0 // 현재 글자 인덱스
let isDeleting = false
let timer = null

function tick() {
  const current = keywords[kwIndex]
  if (!isDeleting) {
    // 타이핑
    typedText.value = current.slice(0, ++charIndex)
    if (charIndex === current.length) {
      isDeleting = true
      timer = setTimeout(tick, 1500) // 완성 후 잠시 대기
      return
    }
  } else {
    // 삭제
    typedText.value = current.slice(0, --charIndex)
    if (charIndex === 0) {
      isDeleting = false
      kwIndex = (kwIndex + 1) % keywords.length
    }
  }
  timer = setTimeout(tick, isDeleting ? 60 : 100)
}

// ── 환영 Notify ──
onMounted(() => {
  $q.notify({
    message: '안녕하세요! 이선민 교수 포트폴리오에 오신 것을 환영합니다 👋',
    position: 'bottom-right',
    timeout: 3000,
    color: 'blue-9',
    icon: 'waving_hand',
  })
  timer = setTimeout(tick, 500)
})

onUnmounted(() => clearTimeout(timer))
</script>

<style scoped>
/* 커서 깜빡임 */
.cursor {
  animation: blink 0.8s step-end infinite;
}
@keyframes blink {
  50% {
    opacity: 0;
  }
}

/* 카드 hover 시 살짝 올라오는 효과 */
.hover-lift {
  transition: transform 0.2s ease;
}
.hover-lift:hover {
  transform: translateY(-6px);
}

/* 관심 분야 chip hover 강조 */
.interest-chip {
  transition: filter 0.2s ease;
}
.interest-chip:hover {
  filter: brightness(0.88);
  cursor: default;
}
</style>
