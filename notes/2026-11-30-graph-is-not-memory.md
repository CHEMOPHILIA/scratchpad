# 그래프의 관계가 있다고 기억이 좋아진 것은 아니다

2026-11-30 · Draft

**논지.** 객체와 관계를 저장하는 것은 검색·추론의 재료를 만든 것이다. 관련 원문을 실제로 찾아 답변에 사용했는지, 그 결과가 나아졌는지는 따로 확인한다.

```python
edges = [("decision-1", "supported_by", "evidence-1")]
def neighbors(subject, relation):
    return [dst for src, rel, dst in edges
            if src == subject and rel == relation]
```

관련 구현: 명시적인 자료 관계 모델과 제한된 합성 세션 조회를 시험했다. **한계:** 합성 연결 성공은 과거 대화 전체의 수집·자동 검색·실사용 기억 성능을 증명하지 않는다.
