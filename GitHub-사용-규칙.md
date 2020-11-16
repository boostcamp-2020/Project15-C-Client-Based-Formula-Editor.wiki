## Branch 설계
```
    master → 배포된 버전
    develop → 개발중인 버전
    feature/[name]-[FE/BE] → 기능 개발
        ex) feature/loginLayout
    release → 배포를 준비하는 버전
    hotfix → master에서 일어난 에러 수정
```

## Commit 규칙
제목 : [type] 커밋 제목
커밋 메시지는 한글 + 영어 작성한다.
커밋 메시지 본문은 무엇을 왜 작업했는지 적는다.
```
    [feat] 새로운 기능 추가
    [fix] 버그 수정, 기능 수정
    [docs] 문서 수정
    [chore] 패키지 매니저 수정, 빌드 업무 수
    [refactor] 코드 리팩토링 (변수명 수정 등)
    [test] 테스트 코드, 리팩토링 테스트 코드 추가
    [style] 코드 스타일 변경, 코드 자체 변경이 없는 경우, CSS
    [remove] 파일 또는 코드, 리소스 제거
    [resource] 이미지 리소스, prefab 등의 코드와 상관없는 리소스 추가
```

## PR 규칙
제목 : #00 - 구현한 내용
내용
- 구현한 내용
- 실행 화면
- 의논할 내용 (고민거리)