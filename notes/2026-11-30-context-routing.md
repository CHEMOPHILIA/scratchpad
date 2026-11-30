# 필요한 정본만 읽는 맥락 라우팅

2026-11-30 · Draft

**논지.** 장기 프로젝트를 다시 시작할 때 모든 과거 기록을 읽으면 오래된 결정이 현재 요청을 덮기 쉽다. 먼저 주제별 현재 진입점을 고른 다음, 판단에 필요한 원문만 확장한다.

```python
def locate(topic, current_index):
    ref = current_index.get(topic)
    return {"status": "FOUND", "ref": ref} if ref else {"status": "UNKNOWN"}
```

관련 구현: 업무별 현재 정본과 원자료 라우터, 재개용 스킬을 연결했다. **한계:** 이 예시는 진입점 선택만 표현한다. 실제 원문 접근·최신성·실사용 재개 성공은 별도로 확인해야 한다.
