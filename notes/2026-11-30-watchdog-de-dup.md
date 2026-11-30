# 감시기 역시 중복 경보를 막아야 한다

2026-11-30 · Draft

**논지.** 반복 실행되는 감시기는 같은 장애를 매번 새 문제로 보고할 수 있다. 장애의 안정된 키와 마지막 관측 상태를 비교해 새 사건에만 반응해야 한다.

```python
def alert_needed(event_key, current_state, previous):
    before = previous.get(event_key)
    return current_state == "FAILED" and before != "FAILED"
```

관련 구현: 주기 실행·장애 감시·중복 이슈 억제와 상태 변경 후속 처리 경로를 구축하고 회귀검사했다. **한계:** 이 함수는 상태 전환 판정만 보인다. 알림 전달 성공, 복구 완료, 실시간 감시 보장은 아니다.
