# 원본의 발생시각과 내가 처음 본 시각은 다르다

2026-11-30 · Draft

**논지.** 변경분을 모아 관찰할 때 같은 사건을 여러 번 기록하거나 조회 시각을 실제 사건 시각으로 바꾸면 시간 분석이 왜곡된다. 출처·판본·변경유형으로 사건 키를 만들고 관측시각을 따로 둔다.

```python
def event_key(source, revision, kind):
    return (source, revision, kind)

def should_record(key, observed_keys):
    return key not in observed_keys
```

관련 구현: 여러 업무 앱의 변경 관측 모델에 중복 키·시간 구분·검증 단계와 무변경 무알림 원칙을 반영했다. **한계:** 이벤트 기록 수는 실제 행동 시간, 성과, 인과를 자동으로 나타내지 않는다.
