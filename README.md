# 확률 탐험대

아이들과 함께 푸는 확률 퀴즈 안드로이드 앱입니다.

- **설치**: [Releases의 최신 APK](../../releases/latest)를 갤럭시 탭에서 받아 설치합니다. 처음 한 번은 "출처를 알 수 없는 앱 설치"를 허용해야 합니다.
- **문제 업데이트**: `questions.json`에 문제를 추가하면 앱이 켜질 때 자동으로 받아옵니다. 앱을 다시 설치할 필요가 없습니다.
- **앱 수정**: `app/` 아래 코드를 바꿔서 push하면 GitHub Actions가 APK를 다시 만들어 Releases에 올립니다.

## questions.json 형식

```json
[
  {
    "q": "문제",
    "choices": ["보기1", "보기2", "보기3"],
    "answer": 0,
    "explain": "아이에게 해 줄 설명 (줄바꿈은 \n)",
    "level": 1,
    "viz": null
  }
]
```

`level`: 1 쉬움, 2 보통, 3 어려움. `viz`: `dice2`, `die1`, `coins`, `bag`, `spin` 중 하나 또는 `null`.
