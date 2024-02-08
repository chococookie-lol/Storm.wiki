# 개발 프로세스
### Project 생성
Storm은 Agile하게 진행하며 가장 큰 단위는 `Project`입니다. 
필요에 따라(스프린트 등) `Github Project`를 `[TEMPLATE] Storm Project`를 이용해 생성합니다.

### Project Item 생성
가장 먼저 해야할 일을 `TODO`에 추가합니다. 

### Issue 연동
이후 스스로 진행할 아이템을 골라 Issue로 변환한 후 자신에게 할당합니다. 

> 해당 Issue에 관한 내용은 모두 Issue에 기록합니다.

태스크를 진행할 때 필요한 정보, 목적 등을 Issue **맨 처음 Commnet**에 기록합니다.

이후에 태스크를 진행하며 결정된 사항은 **새로운 Comment**로 기록합니다.

### Branch 생성
코드 작업이 필요하면 Issue의 Development 탭에서 `Create a branch`를 이용해 새로운 브랜치를 생성합니다.

브랜치 생성 규칙은 다음과 같습니다.
```
{feat or fix or etc...}/{somethin-to-do}
// 예시
feat/new-great-feature
```

### Pull Request 작성
개발을 완료한 이후 `Pull Request`를 생성합니다. 
Issue에 기록되지 않은 추가적인 사항이 있다면 `Pull Request`에 작성합니다.

> Pull Request는 항상 Issue에 연동되어있으므로 같은 내용이라면 작성하지 않아도 됩니다.
