# 쓰기 결과가 불명확할 때는 먼저 조회한다

2026-11-30 · Draft

**논지.** 네트워크 응답이 사라졌다고 원격 쓰기가 실패한 것은 아니다. 곧바로 재전송하면 중복 생성이 생길 수 있다. 같은 대상과 의도된 내용이 이미 존재하는지 먼저 비교한다.

```python
def next_step(readback_digest, expected_digest):
    if readback_digest == expected_digest:
        return "KEEP_EXISTING"
    if readback_digest is None:
        return "HOLD_AND_INVESTIGATE"
    return "CONFLICT_REVIEW"
```

관련 구현: 업무 ID·시도 ID 분리, 결과 재조회와 중복 작업 억제 경로를 구현했다. **한계:** 조회에서 값이 없다고 안전한 재시도가 자동 보장되지는 않는다.
