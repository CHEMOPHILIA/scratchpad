# 출처는 링크보다 사건 관계가 중요하다

2026-11-30 · Draft

**논지.** 출처 URL만 적으면 어떤 판본을 어느 실행에서 읽었고 어떤 결과가 나왔는지 알기 어렵다. 입력 자료, 실제 실행, 출력 결과를 다른 객체로 기록한다.

```python
receipt = {
    "entity": {"id": "sample-input", "revision": "v2"},
    "activity": {"id": "sample-run", "used": "sample-input"},
    "result": {"id": "sample-output", "generated_by": "sample-run"},
}
```

관련 구현: W3C PROV 개념을 사용한 실행·증거 영수증과 버전 연결을 시험했다. **한계:** 출처 기록은 내용의 진실성이나 실행자의 신뢰성을 자동 보증하지 않는다.
