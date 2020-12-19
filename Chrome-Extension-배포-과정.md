- 검수 중입니다. 검수 완료 후 배포 성공하면 업데이트 할 예정입니다.

## 검수 과정

- Extension 프로그램이 완성되어있다는 가정하에서 진행합니다

### 0. 새 항목 추가

![image](https://user-images.githubusercontent.com/23556120/102691826-c1234e00-4252-11eb-8c4a-23ce53dd7849.png)

1. Chrome Web Store에 로그인을 진행합니다. 새 항목을 누릅니다.
2. 완성한 Extension 소스를 압축을 진행하고, 압축한 파일을 새 항목 추가에 넣어줍니다.

### 1. 스토어 등록 정보

![image](https://user-images.githubusercontent.com/23556120/102691916-5aeafb00-4253-11eb-884f-b326a345a92f.png)

1. 스토어 등록 정보에 패키지 제목과 요약은 manifest.json의 파일을 기반으로 채워집니다.
2. 차근히 스토어 등록 정보를 채우시면 됩니다.
3. 주의할 점
   - 설명에는 이상한 단어가 쓰이면 안 됩니다.
   - 설명에는 단어의 중복이 5번 이상 일어나면 안 됩니다.
   - 설명에 제목과 요약을 또 다시 반복해서 작성하면 안 됩니다.
   - 관련 URL : https://developer.chrome.com/docs/webstore/spam-faq/#keyword-spam
   - 관련 URL : https://developer.chrome.com/docs/webstore/program_policies/#spam
   - 위의 URL과 관련 문서를 참고하시면, 검수를 수월하게 통과하실 수 있습니다.

![image](https://user-images.githubusercontent.com/23556120/102692017-009e6a00-4254-11eb-8d85-89bbc269f1d3.png)

1. 캡쳐화면과 프로모션 타일을 채워줍니다. (프로모션 타일은 선택 사항입니다.)
2. 추가 입력란도 자신의 서비스에 맞게 잘 채워줍니다.

<br/>

### 2. 개인 정보 보호

![image](https://user-images.githubusercontent.com/23556120/102692061-465b3280-4254-11eb-911f-79584af60f36.png)

1. manifest.json에서 permission에 추가한 부분에 관련해서 이유를 작성해줍니다.
2. 하단에 사용자 데이터 사용 부분은 본인의 서비스에 맞게 작성해줍니다.

<br/>

### 3. 가격 및 배포

1. 이 부분도 본인의 서비스에 맞게 작성해줍니다.



