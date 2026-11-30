# 자동 감지 결과는 최종 추천이 아니다

2026-11-30 · Draft

**논지.** 검색 알림이나 공개 API에서 얻은 항목은 검토 후보일 뿐이다. 실제 상태, 진위, 비용, 이용조건을 확인하기 전에 추천이나 구매 결정으로 승격하면 위험하다.

```python
def classify(item):
    if not item.get("source_verified"):
        return "UNVERIFIED_SOURCE"
    if not item.get("conditions_checked"):
        return "CANDIDATE_ONLY"
    return "READY_FOR_HUMAN_REVIEW"
```

관련 구현: 허용된 알림/API 입력을 분석하는 후보 파이프라인과 중복 감지·안전 차단을 만들었다. **한계:** 실제 외부 검색의 상시 가동이나 항목의 최신성은 이 예시로 증명할 수 없다. 원래 감시 업무는 사용자 지시에 따라 중지된 상태다.
