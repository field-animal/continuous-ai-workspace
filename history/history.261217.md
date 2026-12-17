# 변경 이력 - 2026-12-17

## (14:27 KST) - Antigravity

- **[Docs] 초기 AI 확장 OAuth 콜백 대처 안내 `README.md` 게시 및 에이전트별 분기·`docker.sock` 무관성 보완 (`v0.1.19-261217`)**
  - **작업자**: Antigravity
  - **대응 버전**: `0.1.19-261217` (`./VERSION`)
  - **대상**:
    - `./README.md`, `./FAQ.md`
    - `./VERSION`, `./bin/caw`
    - `./history/history.261217.md` (신규)
  - **내용**:
    1. `./README.md`의 `## 3. 설치 및 적용 가이드` 말미에 `### 초기 AI 확장 로그인 안내 (컨테이너 OAuth 콜백 대처)` 절을 신설하여, 컨테이너 네트워크 네임스페이스 격리에 따른 `localhost:<포트>` 콜백 실패 원인이 호스트 Docker 소켓(`docker.sock`, `CAW_ENABLE_DOOD`) 마운트 여부와 무관함을 명시하고 `code-server` 내장 터미널 `curl -i` 공통 해결 절차를 안내.
    2. Claude Code(VS Code 기본 Webview 채널 및 CLI 인증 코드 붙여넣기, `~/.claude/.credentials.json` 즉시 공유)와 Google Antigravity / Gemini(`ide-[0-9]+.<도메인>` 프록시 선행 조건, CAW 래퍼 `agy` vs 단독 CLI 저장소 경로 차이에 따른 심볼릭 링크 반영 조건, 원격 터미널 로그인 시 동일 네트워크 공간 내 콜백 전달 규칙) 간 분기점을 `./README.md`와 `./FAQ.md` Q5에 구분 반영.
