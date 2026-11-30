# 같은 입력·목표·버전이면 같은 작업으로 보기

2026-11-30 · Draft

**논지.** 파일 이름이나 실행 시각으로만 작업을 구분하면 같은 일을 여러 번 실행하기 쉽다. 입력의 실제 바이트와 목표·변환기 판본을 묶어 작업 키를 만든다.

```python
import hashlib
def job_key(data: bytes, goal: str, version: str) -> str:
    payload = repr((hashlib.sha256(data).hexdigest(), goal, version))
    return hashlib.sha256(payload.encode("utf-8")).hexdigest()
```

관련 구현: 로컬 파일 처리 실행기에 content-addressed blob, 영속 실행 기록, 중복 작업 키를 적용했다. **한계:** 키가 같아도 외부 서비스의 부작용까지 exactly-once로 보장하지는 않는다.
