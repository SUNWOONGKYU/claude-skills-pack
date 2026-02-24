# Claude Skills Pack

Claude Code용 실전 스킬 모음.

## Skills

### 1. `/slideshow` — PPT 슬라이드쇼 웹페이지 생성 + GitHub 공유

콘텐츠를 **슬라이드쇼 형태의 단일 HTML 웹페이지**로 만들고, GitHub에 푸시하여 공유 가능한 URL을 생성한다.

**입력 소스 4가지:**
- 파일 경로 (`.md`, `.html`, `.json`)
- PPT 파일 (`.pptx`) — 원본 색상 유지 추출
- 직접 지시 (`"FX Pooling 시스템 소개 10장"`)
- 디렉토리 (`prototype/` — 코드베이스 기반 자동 생성)

**주요 기능:**
- 키보드/스와이프/전체화면 네비게이션
- 다크/라이트 테마 토글
- 반응형 (모바일/태블릿/PC)
- 외부 의존성 0개 (완전 자립형 단일 HTML)
- PPTX 원본 색상 보존

---

### 2. `/review-evaluate` — 검토 및 5기준 평가 (100점 품질 스코어)

콘텐츠를 **검토(Review)**하여 문제점을 파악하고, **평가(Evaluate)**하여 품질 점수를 부여하는 종합 시스템.

**2단계 프로세스:**

| 단계 | 내용 |
|------|------|
| 1단계 검토 | 문제점 식별, 심각도 분류 (Critical/High/Medium/Low) |
| 2단계 평가 | 5기준 100점 만점 품질 스코어 |

**평가 5기준 (각 20점):**
- 기술적 정확성 (Technical Accuracy)
- 가독성 (Readability)
- 구조 및 구성 (Structure & Organization)
- 완성도 (Completeness)
- 유용성 (Usefulness)

---

## Install

```bash
npx skills add SUNWOONGKYU/claude-skills-pack
```

## Author

**SUNWOONGKYU** — [GitHub](https://github.com/SUNWOONGKYU)

## License

MIT
