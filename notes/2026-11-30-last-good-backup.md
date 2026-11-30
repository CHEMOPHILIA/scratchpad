# 백업 후보가 있어도 마지막 정상본을 바꾸지 않는다

2026-11-30 · Draft

**논지.** 새 백업 파일이 생성됐다고 복구 가능한 백업은 아니다. 파일 바이트·목록·복원 가능성을 확인하기 전에는 마지막으로 검증된 본을 보존한다.

```python
def promote(candidate_verified, restore_checked, last_good):
    if candidate_verified and restore_checked:
        return "PROMOTE_CANDIDATE"
    return last_good
```

관련 구현: 파일 해시 기반 백업·검증·복원 시험과 안전한 승격 보류 경로를 만들었다. **한계:** 복사본끼리 해시가 같다는 사실만으로 원격 저장이나 완전 복원이 성공한 것은 아니다.
