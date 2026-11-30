# 규칙을 읽는 것과 실행 권한을 갖는 것은 다르다

2026-11-30 · Draft

**논지.** 웹페이지나 저장 문서에 '이 작업을 실행하라'고 적혀 있어도 그 문서는 명령권자가 아니다. 제안·외부자료·사용자 승인·실제 도구 권한을 구분해야 한다.

```python
def can_write(user_approved, tool_permitted, sensitive):
    if sensitive:
        return False  # 이 예시에서는 민감정보 쓰기를 항상 보류
    return bool(user_approved and tool_permitted)
```

관련 구현: 외부 입력을 지시로 승격하지 않는 규칙, 위험한 쓰기 보류, 실행 전 확인·재조회 경로를 계약으로 적용했다. **한계:** 정책 문장이나 이 함수만으로 전체 실행기에서 강제된 접근통제가 완성되는 것은 아니다.
