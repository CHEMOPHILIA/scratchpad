# 저장, 검증, 효용은 다르다

2026-11-30 · **Draft**

파일이 저장됐다는 사실만으로 실행이 옳았다거나 사용자에게 유용했다고 말할 수는 없다. **저장 → 결과 확인 → 실제 효용**은 서로 다른 판단이다.

아래 코드는 이 차이를 드러내는 개념 예시이다. 실사용 검증기나 운영 시스템 코드는 아니다.

```python
def report(saved: bool, checked: bool, useful: bool | None) -> str:
    if not saved:
        return "not_saved"
    if not checked:
        return "saved_unverified"
    if useful is None:
        return "verified_utility_unknown"
    return "useful" if useful else "verified_not_useful"
```

핵심은 **검증하지 않은 부분을 성공으로 메우지 않는 것**이다.

**한계:** `checked`의 검증 기준과 `useful`의 측정 방법은 이 짧은 예시에 포함하지 않았다. 따라서 이 코드 자체는 실제 효용을 판정하지 않는다.
