# 표준을 빌리되 구현 범위를 과장하지 않기

2026-11-30 · Draft

**논지.** 공통 데이터 모델과 교환 형식을 새로 만드는 대신 기존 표준의 필요한 부분을 도입한다. 단, 특정 속성이나 표현 형식만 채택한 구현을 그 표준 전체의 적합성 인증으로 부르지 않는다.

```python
profile = {
    "model": "typed-resources-v1",
    "provenance": "entity/activity/agent subset",
    "schema_check": True,
    "external_conformance_certified": False,
}
```

관련 구현: 출처, 이벤트, 버전, 상태, 권한, 보존/복원에 대한 규격 대응표와 일부 형식 검사·변환기를 적용했다. **한계:** 구조적 상호운용성 검사와 실제 서비스 동작·정확성은 서로 다른 문제다.
