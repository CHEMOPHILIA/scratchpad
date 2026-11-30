# 수집 건수보다 대사 가능한 식별자가 중요하다

2026-11-30 · Draft

**논지.** 서로 다른 출처에서 같은 사건을 수집하면 건수가 늘어도 실제 사건은 늘지 않을 수 있다. 출처별 원본 ID와 업무상 거래 ID를 구분하고 미연결·중복을 따로 검사한다.

```python
def duplicate_ids(records):
    seen, duplicates = set(), set()
    for record in records:
        key = (record["source"], record["source_id"])
        if key in seen:
            duplicates.add(key)
        seen.add(key)
    return duplicates
```

관련 구현: 별도 데이터 원장에서 출처·거래·예산·감사 항목을 대사하고 수식/백업 검증을 수행했다. **한계:** 이 코드는 원본 내 중복만 찾는다. 서로 다른 기관의 같은 사건 결합은 추가 근거가 필요하다. 실제 거래·금액·계좌는 게시하지 않는다.
