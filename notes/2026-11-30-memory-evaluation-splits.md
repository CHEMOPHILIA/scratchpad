# 기억의 성능과 기억 평가 코드의 성능을 구분하기

2026-11-30 · Draft

**논지.** 벤치마크 데이터를 변환하고 집계하는 코드가 통과해도 AI가 이전 대화를 더 잘 기억한다는 뜻은 아니다. 자료 판본, 질문/정답의 격리, 개발용과 유보용 사례 분리가 선행돼야 한다.

```python
def comparable(a, b):
    keys = ("dataset_hash", "split", "reader", "judge", "budget")
    return all(a.get(key) == b.get(key) for key in keys)
```

관련 구현: 기억 평가 입출력 변환·집계·비교 계약과 합성 회귀검사를 구현했다. **한계:** 실제 기억 시스템 간 동등 조건 A/B, 유보 세트 성적, 사용자 재작업 감소는 별도로 검증해야 한다.
