# 상태 이름보다 허용된 전이가 중요하다

2026-11-30 · Draft

**논지.** `DONE` 같은 최종 표지만 있으면 어떤 검증을 거쳤는지 알 수 없다. 작업의 상태와 가능한 다음 상태를 명시해 예기치 않은 도약을 막는다.

```python
ALLOWED = {
    "QUEUED": {"RUNNING"},
    "RUNNING": {"FAILED", "NEEDS_REVIEW"},
    "NEEDS_REVIEW": {"APPROVED", "FAILED"},
    "FAILED": {"QUEUED"},
}
def allowed(before, after):
    return after in ALLOWED.get(before, set())
```

관련 구현: 영속 작업 상태, 검수 게이트, 일부 명시적 상태 전이 검사를 적용했다. **한계:** 이 예시는 최소 상태표로 동시성, 자격증명, 실제 승인 주체 검증까지 구현하지 않는다.
