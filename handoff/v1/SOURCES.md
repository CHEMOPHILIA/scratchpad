# 이식 범위와 공개 참고자료

**판본 v1.0.0**

원문 링크는 채택 근거와 제품 화면 확인에 쓰는 공개 참고자료다. Codex가 따를 실행 지시는 이 판본의 [매뉴얼](RUNBOOK.md)에 있다.

## 1차 포함 15개

| 항목 | 제공물에서 찾을 위치 | 공개 참고 근거 |
| --- | --- | --- |
| I1 중요한 답의 전제·반례 | OPERATING의 판단 규칙 | [범위와 충돌의 처리](https://github.com/CHEMOPHILIA/scratchpad/blob/76a4ac9bff55bb56e80414595f03190a20b6932d/notes/2026-11-30-rule-priority-model.md) |
| K1 CURRENT와 정본 경로 | RUNBOOK N, TEMPLATES의 시작 페이지 | [관련 정본 조회](https://github.com/CHEMOPHILIA/scratchpad/blob/76a4ac9bff55bb56e80414595f03190a20b6932d/notes/2026-11-30-context-routing.md) |
| K2 출처 원장 | TEMPLATES의 출처 원장 | [최소 근거 관계](https://github.com/CHEMOPHILIA/scratchpad/blob/76a4ac9bff55bb56e80414595f03190a20b6932d/notes/2026-11-30-provenance-minimum.md) |
| M1 규칙·사실·사건·진행 정보의 구분 | OPERATING의 기록 규칙 | [기억 교정](https://github.com/CHEMOPHILIA/scratchpad/blob/76a4ac9bff55bb56e80414595f03190a20b6932d/notes/2026-11-30-memory-corrections.md), [사건 시각과 관측 시각](https://github.com/CHEMOPHILIA/scratchpad/blob/76a4ac9bff55bb56e80414595f03190a20b6932d/notes/2026-11-30-event-key-observation.md) |
| M2 기억 대장·다음 행동 | RUNBOOK N, TEMPLATES의 작업·기억 대장 | [체크포인트 보존](https://github.com/CHEMOPHILIA/scratchpad/blob/76a4ac9bff55bb56e80414595f03190a20b6932d/notes/2026-11-30-durable-checkpoints.md) |
| E1 반복 수작업과 도구 선택 | OPERATING의 판단 기준, RUNBOOK J의 고정 분기 | [표준의 필요한 부분 재사용](https://github.com/CHEMOPHILIA/scratchpad/blob/76a4ac9bff55bb56e80414595f03190a20b6932d/notes/2026-11-30-versioned-standards.md) |
| E3 Jina 공개 원문 조회 | RUNBOOK J | [Jina Reader](https://github.com/jina-ai/reader), [Jina MCP](https://github.com/jina-ai/MCP) |
| A1 맡긴 범위 내 위임 실행 | OPERATING의 위임 규칙, RUNBOOK 0 | [자료와 권한의 구분](https://github.com/CHEMOPHILIA/scratchpad/blob/76a4ac9bff55bb56e80414595f03190a20b6932d/notes/2026-11-30-authority-as-data.md) |
| H1 요청 범위와 단계 전환 | OPERATING의 범위 규칙 | [명시적 단계 전환](https://github.com/CHEMOPHILIA/scratchpad/blob/76a4ac9bff55bb56e80414595f03190a20b6932d/notes/2026-11-30-explicit-state-transitions.md) |
| H2 ChatGPT↔Claude 인계 | TEMPLATES의 두 AI 사이 인계 9항목 | [체크포인트 보존](https://github.com/CHEMOPHILIA/scratchpad/blob/76a4ac9bff55bb56e80414595f03190a20b6932d/notes/2026-11-30-durable-checkpoints.md), [실행과 결과 상태](https://github.com/CHEMOPHILIA/scratchpad/blob/76a4ac9bff55bb56e80414595f03190a20b6932d/notes/2026-11-30-separate-object-and-run-state.md) |
| T1 판단·추론 표시 | OPERATING의 판단 규칙, TEMPLATES의 영수증 | [저장·검증·효용](https://github.com/CHEMOPHILIA/scratchpad/blob/76a4ac9bff55bb56e80414595f03190a20b6932d/notes/2026-11-30-saved-verified-useful.md) |
| T2 원출처 우선 | OPERATING의 원문 규칙, TEMPLATES의 출처 원장 | [W3C PROV Overview](https://www.w3.org/TR/prov-overview/), [최소 근거 관계](https://github.com/CHEMOPHILIA/scratchpad/blob/76a4ac9bff55bb56e80414595f03190a20b6932d/notes/2026-11-30-provenance-minimum.md) |
| T3 짧은 판단 영수증 | TEMPLATES의 판단 영수증 | [최소 근거 관계](https://github.com/CHEMOPHILIA/scratchpad/blob/76a4ac9bff55bb56e80414595f03190a20b6932d/notes/2026-11-30-provenance-minimum.md) |
| F1 결론을 바꾸는 정보 위주 탐색 | OPERATING의 탐색 종료 기준 | [관련 정본 조회](https://github.com/CHEMOPHILIA/scratchpad/blob/76a4ac9bff55bb56e80414595f03190a20b6932d/notes/2026-11-30-context-routing.md) |
| F2 기존 수고와 새 부담의 비교 | OPERATING의 도구·비용 기준 | [저장·검증·효용](https://github.com/CHEMOPHILIA/scratchpad/blob/76a4ac9bff55bb56e80414595f03190a20b6932d/notes/2026-11-30-saved-verified-useful.md) |

다음 자료는 초기 구조와 배포 방식의 실무 근거다.

| 초기 구성 | 공식 또는 공개 자료 |
| --- | --- |
| 두 AI 프로젝트 | [ChatGPT Projects](https://help.openai.com/en/articles/10169521-projects-in-chatgpt), [Claude Projects](https://support.claude.com/en/articles/9519177-how-can-i-create-and-manage-projects) |
| Notion 조건부 연결 | [Notion MCP](https://developers.notion.com/guides/mcp/get-started-with-mcp), [ChatGPT 커스텀 연결](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt), [Claude 원격 연결](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp) |
| 저장 필터와 마감 점검 | [Todoist 필터](https://www.todoist.com/help/todoist/features/introduction-to-filters-V98wIH), [일정과 시각의 공개 규격 RFC 5545](https://www.rfc-editor.org/rfc/rfc5545) |
| 비공개 작업 저장소 | [GitHub 가입](https://docs.github.com/en/account-and-profile/how-tos/account-management/creating-an-account-on-github), [저장소 만들기](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-new-repository) |
| 정본과 최초 복구 사본의 접근 범위 | [Notion 공유와 권한](https://www.notion.com/help/sharing-and-permissions), [Notion 콘텐츠 내보내기](https://www.notion.com/help/export-your-content), [Drive 파일 공유 설정](https://support.google.com/drive/answer/2494822?hl=en), [마지막 정상본 보존](https://github.com/CHEMOPHILIA/scratchpad/blob/76a4ac9bff55bb56e80414595f03190a20b6932d/notes/2026-11-30-last-good-backup.md) |
| 고정 링크 배포 | [GitHub 고정 링크](https://docs.github.com/en/repositories/working-with-files/using-files/getting-permanent-links-to-files) |
| 불명확한 저장 결과·재시도 | [재시도 전 읽기](https://github.com/CHEMOPHILIA/scratchpad/blob/76a4ac9bff55bb56e80414595f03190a20b6932d/notes/2026-11-30-unknown-write-retry.md) |

공개 설명은 출처의 원문 위치를 가리킨다. 공개용 빈 예시와 매뉴얼에 실제 사용자 기록이나 승인값은 들어 있지 않다.
