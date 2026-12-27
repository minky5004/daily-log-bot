# daily-log-bot

📎 [Notion 정리](https://app.notion.com/p/3e47b7516d7c81df84d9f28c007b1ffa)

![CI](https://github.com/minky5004/daily-log-bot/actions/workflows/ci.yml/badge.svg)

> 하루 한 번, 전날 GitHub 에 올린 커밋과 PR 을 모아 TIL 한 편으로 정리하고 [study-log](https://study-log-n6ez.onrender.com) 에 올리는 봇

**산출물 — [봇이 올린 기록](https://study-log-n6ez.onrender.com/logs?keyword=%EA%B0%9C%EB%B0%9C%20%EA%B8%B0%EB%A1%9D)** — 로그인 없이 열람 · 무료 티어 · 첫 접속은 기동 대기 약 3분

자체 화면이 없는 도구라 결과물은 study-log 에 쌓이는 기록이다. 계정의 모든 리포를 보되 코딩테스트 풀이 리포는 빼고,
비공개 리포는 이름과 내용을 지운 채 건수와 시각만 남긴다.

![study-log 에 올라간 노트](docs/screenshots/note.png)

## 파이프라인

| 단계 | 하는 일 | 산출물 |
| --- | --- | --- |
| `collect` | GitHub 커밋·PR 조회 · KST 하루를 UTC 구간으로 변환 | `DailyActivity` |
| `anonymize` | private 리포 세부 제거 — 이후 단계가 보는 유일한 입력 | `AnonymousDay` |
| `summarize` | Gemini REST 호출 · 빈 값·상한 초과 검증 | `TilDraft` |
| `assemble` | 세션 합산 · 프론트매터 마크다운 조립 · 태그 | `TilNote` |
| `upload` | 중복 선판정(요약 앞) · 폼 로그인 · multipart `/import`(조립 뒤) | study-log 등록 |

표 순서와 달리 `upload` 의 중복 선판정은 `summarize` 보다 먼저 돈다 — 이미 게시된 날에
Gemini 호출을 태우지 않기 위해서.

## 기술 스택

| 구분 | 기술 |
|---|---|
| Language | Java 21 |
| Build | Gradle 9.5.1 · `application` 플러그인으로 `./gradlew run` |
| HTTP · JSON | JDK `HttpClient` · Jackson (프레임워크 없음 · 직접 의존 1개) |
| 외부 | GitHub REST · Gemini `gemini-3.6-flash`(막힌 날 `gemini-2.5-flash`) 무료 티어 · study-log 폼 로그인과 `/import` |
| 실행 주체 | GitHub Actions `schedule` cron |
| Test | JUnit 5 · GitHub · Gemini · study-log 실제 호출 없는 판단 테스트 |

## 실행

실행 주체는 러너 — 로컬 실행은 검증 통로 · 전제는 JDK 21 · 시크릿 넷 · 변수 하나.

```bash
git clone https://github.com/minky5004/daily-log-bot.git && cd daily-log-bot
export GH_PAT=ghp_...                  # repo 범위 · 계정 전체 조회
export GEMINI_API_KEY=...
export STUDYLOG_BASE_URL=https://study-log-n6ez.onrender.com
export STUDYLOG_USERNAME=... STUDYLOG_PASSWORD=...
./gradlew run                          # 어제 하루를 수집 → 요약 → 조립 → 업로드
TARGET_DATE=2026-09-25 ./gradlew run   # 지정한 하루 · KST 오늘 이후는 거부
```

다섯 중 하나라도 누락 시 수집 전 중단 — 계정 전체를 다 돌고 나서야 키의 부재를 아는 실행은
GitHub 호출만 태우고 끝나는 것.

러너에서 밟는 통로.

```bash
gh workflow run daily-log.yml --ref dev -R minky5004/daily-log-bot
gh workflow run daily-log.yml --ref dev -f dry_run=true -R minky5004/daily-log-bot   # 올리지 않고 마크다운만
gh workflow run daily-log.yml --ref dev -f date=2026-09-25 -R minky5004/daily-log-bot  # 빠진 날 되살리기
```

## 구조

```
daily-log-bot/
├── .github/workflows/
│   ├── ci.yml                    푸시마다 빌드 · 테스트
│   └── daily-log.yml             매일 00:07 KST 예약(실제 시작은 보통 몇 시간 뒤) · 90분 뒤 백업 예약 · 수동 실행(날짜 지정 되돌리기 · dry-run) · 결번 확정 시 실패 이슈
└── src/main/java/com/minky/dailylogbot/
    ├── DailyLogBot.java              진입점 — 수집 → 요약 → 조립 → 업로드
    ├── collect/                      GitHub 조회 · KST 하루를 UTC 구간으로(DayWindow)
    ├── anonymize/                    private 세부 제거 — 이후 단계가 보는 유일한 입력
    ├── summarize/                    Gemini REST 호출 · 응답 검증(빈 값 · 상한 초과는 실행 실패)
    ├── assemble/                     세션 합산 · 프론트매터 마크다운 조립 · 태그
    └── upload/                       중복 선판정 · 폼 로그인 · _csrf 파싱 · multipart /import
```

수집 · 요약 · 업로드 셋 다 얇은 전송(`GitHubClient` · `GeminiClient` · `StudyLogClient`)과 판단
(`ActivityCollector` · `Summarizer` · `Uploader`)의 분리 — 실제 호출 없는 판단 테스트를 위한 선.
