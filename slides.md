---
theme: default
title: LMS 샘플 강의 자료
transition: slide-left
mdc: true
layout: cover
---

# LMS 샘플 강의 자료

Slidev로 만드는 인터랙티브 강의 슬라이드

<div class="pt-12">
  <span class="px-2 py-1 rounded text-sm opacity-75">Sample Material Repository</span>
</div>

---

# 학습 목표

이번 샘플 강의 자료에서 다루는 핵심 주제입니다.

<v-clicks>

- **Markdown 기반 슬라이드 작성**: 코드와 텍스트를 한 파일에서 직관적으로 관리
- **코드 하이라이팅 및 실시간 데모**: 단계별 라인 강조로 핵심 로직 설명
- **Git 기반 강의 자료 버전 관리**: 변경 이력 추적 및 자동화된 배포 파이프라인 연동

</v-clicks>

---

# 코드 예제

학습 진행률을 계산하는 TypeScript 유틸리티 함수 예제입니다.

```ts {1-4|6-11}
export interface CourseProgress {
  completedLessons: number
  totalLessons: number
}

export function calculateProgress(progress: CourseProgress): number {
  if (progress.totalLessons <= 0) {
    return 0
  }
  return Math.round((progress.completedLessons / progress.totalLessons) * 100)
}
```

---
layout: center
class: text-center
---

# 요약 및 Q&A

<div class="text-left inline-block my-4">

- Markdown으로 빠르게 강의 슬라이드 제작
- 코드 하이라이팅과 애니메이션 지원
- Git 저장소 기반의 간편한 관리 및 배포

</div>

감사합니다!
