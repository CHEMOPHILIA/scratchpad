# 규칙이 충돌할 때는 적용 대상과 우선순위부터 정한다

2026-11-30 · Draft

**논지.** 두 규칙을 각각 옳다고 적어도 같은 객체에 동시에 적용하면 모순될 수 있다. 먼저 대상·유효 조건·우선순위·예외를 명시해야 실제 의사결정에 쓸 수 있다.

```python
def applicable(rule, context):
    return all(context.get(k) == v for k, v in rule["when"].items())

def select_rule(rules, context):
    matches = [r for r in rules if applicable(r, context)]
    return max(matches, key=lambda r: r["priority"]) if matches else None
```

관련 구현: 업무별 판단 모델에 제약·권한·예외와 결정을 남기는 영수증 구조를 적용했다. **한계:** 동일 우선순위 충돌, 법률적 효력, 임의의 정책 해석까지 자동 해결하는 범용 규칙 엔진은 아니다.
