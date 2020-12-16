## ✔️ 목표
→ 만든 프로젝트를 실제 **웨일 스토어**에 배포해보기!  
→ ["수식 셰프" 프로젝트 다운 링크](https://store.whale.naver.com/detail/fjifenfnigndpihijgnnaoadjodljkla)

## 🐳 Whale Extension

→ **확장앱(Browser Extension)이란** 브라우저에 설치하여 브라우저의 기능을 확장하는 작은 애플리케이션

→ Chrome기반 오픈 소스를 활용하였기 때문에 대부분의 API가 호환이 됨

→ **호환 스토어**를 통해 Chrome 확장프로그램을 Whale 에서도 사용가능!

## 🔍 배포 과정

1. 웨일 확장 프로그램에 등록할 프로젝트 작성
2. 프로젝트를 압축하여 .zip 파일로 저장 (React 프로젝트의 경우 build 후 dist 폴더 압축)
3. [https://store.whale.naver.com/extensions/new](https://store.whale.naver.com/extensions/new) 접속 후, **개발자** 등록
4. [https://store.whale.naver.com/developers/dashboard](https://store.whale.naver.com/developers/dashboard) 접속 후, **새로운 확장앱** 추가  버튼 클릭
![Untitled](https://user-images.githubusercontent.com/60457112/102376057-8fb64280-4006-11eb-82b7-01b48554faf2.png)

5. 2번에서 압축한 폴더 업로드

![Untitled (1)](https://user-images.githubusercontent.com/60457112/102376064-91800600-4006-11eb-9fe5-1179389312a1.png)

6. 확장앱 관리 필수 사항들 작성 후 리뷰 요청 버튼 클릭 (**이미지나 아이콘은 사이즈 확인 필수**)

```tsx
언어 (필수)
앱 아이콘 (필수)
스크린샷 이미지 (필수)
상세 설명
새로운 기능
분류 (필수)
지역
성인용 콘텐츠
공개 설정
```

![Untitled (2)](https://user-images.githubusercontent.com/60457112/102376065-92b13300-4006-11eb-8a4b-0c8d9b1a81fc.png)

![Untitled (3)](https://user-images.githubusercontent.com/60457112/102376066-93e26000-4006-11eb-86a6-a821d92c88ec.png)

7. 검수를 통과하면 [웨일 스토어](https://store.whale.naver.com/extensions/popular)에 자동으로 등록된다.

→ 검수는 **평균 1~3일** 정도의 시간이 소요됩니다

![Untitled (4)](https://user-images.githubusercontent.com/60457112/102376070-947af680-4006-11eb-8ccc-0e04019da83a.png)