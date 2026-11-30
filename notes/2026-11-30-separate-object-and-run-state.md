# 파일·실행·업무 결과를 같은 상태로 부르지 않기

2026-11-30 · Draft

**논지.** 작업이 끝났다는 응답, 결과 파일의 저장, 업무 효과는 서로 다른 사건이다. 한 개의 `success` 값에 합치면 부분 성공을 완전 성공으로 오판한다.

```python
def outcome(run_ok, artifact_readback, business_effect):
    if not run_ok:
        return "RUN_FAILED"
    if not artifact_readback:
        return "ARTIFACT_UNVERIFIED"
    if business_effect is None:
        return "EFFECT_UNKNOWN"
    return "EFFECT_CONFIRMED" if business_effect else "EFFECT_NOT_CONFIRMED"
```

관련 구현: 실행 원장·증거·결과 판정을 분리하고 재조회 검사를 연결했다. **한계:** 이 코드는 상태 차이를 설명하는 최소 예시이며 실제 서비스 성공을 검증하지 않는다.
