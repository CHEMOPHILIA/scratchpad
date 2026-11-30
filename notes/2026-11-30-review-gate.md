# 구조 검사 통과는 인간 검수 통과가 아니다

2026-11-30 · Draft

**논지.** 문서를 읽어 표와 필드를 추출하는 일은 자동화할 수 있어도 그 내용이 현장에서 옳다는 판단은 별개다. 형식 검사만 통과한 결과를 확정본으로 출고하지 않는다.

```python
def release_state(structure_ok, semantic_reviewed):
    if not structure_ok:
        return "BLOCKED"
    if not semantic_reviewed:
        return "NEEDS_REVIEW"
    return "REVIEWED"
```

관련 구현: 변환 어댑터와 품질 검사를 분리하고 검수대기 상태를 도입했다. **한계:** `REVIEWED`는 예시에서 검수 완료 표시일 뿐, 자동 송출·배포 승인 코드가 아니다.
