# 장시간 실행 결과보다 재개할 지점을 먼저 보존하기

2026-11-30 · Draft

**논지.** 긴 분석이나 변환은 마지막에 보고서를 한 번 쓰는 방식보다 중간 상태를 꾸준히 보존하는 편이 장애에 강하다. 외부에 보여주는 진행률은 내부 원본과 구별한다.

```python
def progress_view(checkpoint):
    return {
        "completed": checkpoint["completed"],
        "total": checkpoint["total"],
        "digest": checkpoint["digest"],
    }
```

관련 구현: 로컬 체크포인트와 별도 저장소의 비민감 진행상황 미러링을 분리했다. **한계:** 진행률과 해시만으로 분석의 내용 정확성이나 최종 작업 완료를 증명하지 않는다. 원본 자료는 공개하지 않는다.
