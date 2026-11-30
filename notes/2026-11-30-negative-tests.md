# 정상 사례만 통과하는 검사는 약하다

2026-11-30 · Draft

**논지.** 자동화에서 중요한 실패는 잘못된 자료를 정상처럼 받아들이는 경우다. 허용해야 할 입력뿐 아니라 거절해야 할 입력을 독립된 사례로 고정해 퇴행을 확인한다.

```python
def contract_ok(record):
    return (
        isinstance(record.get("revision"), str)
        and record.get("state") in {"READY", "BLOCKED"}
    )

assert contract_ok({"revision": "v1", "state": "READY"})
assert not contract_ok({"revision": None, "state": "READY"})
assert not contract_ok({"revision": "v1", "state": "DONE"})
```

관련 구현: 형식·상태·출처 연결·잘못된 버전·변조·경로 이탈 등의 반례 검사를 회귀검사에 추가했다. **한계:** CI 통과는 배포 환경 전체나 사용자 효용의 증명이 아니다.
