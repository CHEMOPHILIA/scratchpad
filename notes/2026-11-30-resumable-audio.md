# 긴 음성 처리에서 중요한 것은 재개 가능성

2026-11-30 · Draft

**논지.** 장시간 입력을 한 번에 처리하면 중단 이후 처음부터 반복할 위험이 있다. 입력 판본과 구간 식별자를 고정하고 완료된 구간을 검증한 뒤 남은 구간만 처리한다.

```python
def missing_chunks(planned, verified):
    return [chunk for chunk in planned if chunk not in verified]
# planned: 고정된 입력 버전의 청크 ID 집합
# verified: 결과 해시를 재확인한 청크 ID 집합
```

관련 구현: 청크 체크포인트·환경 재사용·조건부 복원·출력 전달 대기열을 가진 음성 처리 실행 경로를 구축·시험했다. **한계:** 이 예시에는 실제 음성 인식기·음질·전사 정확도·외부 전달이 포함되지 않는다.
