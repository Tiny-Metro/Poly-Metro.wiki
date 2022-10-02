# Contents
- 진행 상황 보고 및 차주 계획 논의
- 개인 개발내역 보고 및 피드백
- 컨벤션 설정 및 브랜치 분리

# In Progress
- 개인 진행도
  - [cstrnull00](https://github.com/cstrnull00) & [seong0929](https://github.com/seong0929) : 게임 내 발생 이벤트 구체화
  - [ruru14](https://github.com/ruru14) : Manager 클래스 추상화
  - [AzureSoda](https://github.com/AzureSoda) : 카메라 이동 샘플 구현
  - [KimDa99](https://github.com/KimDa99) : 게임 내 UI연출 구체화 및 시안 작성
  - [yoon-H](https://github.com/yoon-H) : Data Save 기능 추상화 / Visual Studio에서 발생하는 UE Error 해결중

- 컨벤션 설정
  - 변수는 카멜 및 헝가리안 표기법 사용
    ```
    int camelCase;
    std::string strHungarianCase;
    ``` 
  - 함수는 파스칼 표기법 사용
    ```
    void PascalCase() { }
    ```
  - 매크로 및 enum은 대문자와 언더바(_) 사용
    ```
    #define THIS_IS_MACRO 1234;
    enum COLOR {
        COLOR_BLACK,
        COLOR_WHITE
    };
    ```
  - 한 줄 짜리 조건문, 반복문에도 중괄호 사용하기
    ```
    if(isValid) {
        // Logic
    }
    for(auto i : arr) {
        // Logic
    }
    ```
  - 함수 시작 중괄호는 붙여서 사용
    ```
    int main() {
        // Logic
        return 0;
    }
    ```
  - 브랜치 컨벤션
    - master : 배포 가능한 버전
    - develop : 개발 완료된 기능들을 머지해둘 브랜치
    - feature : 개발중인 feature를 나눌 브랜치
      - feature/{feature_name}/#{issue_number}의 형태로 분리

- 기타
  - 파일로 분리가 필요한 데이터 구체화 필요
    - Ex) 상점 아이템의 가격 (밸런스 조절 등에 필요)
    - Ex) 맵 데이터
  - 브랜치 분리

# TODO
- [cstrnull00](https://github.com/cstrnull00) & [seong0929](https://github.com/seong0929) : 현재까지 추가된 내용 검토, 구체적인 맵 시안 작성
- [ruru14](https://github.com/ruru14) : GridGenerator 마이그레이션
- [AzureSoda](https://github.com/AzureSoda) : 카메라 이동 구현, Android 환경 설정
- [KimDa99](https://github.com/KimDa99) : 인게임 HUD, 팝업창 정리, Make An Object Follow A Spline Path
  - [Sample URL](https://www.youtube.com/watch?v=-V6D5WtemMI)
- [yoon-H](https://github.com/yoon-H) : Visual Studio 환경 안정화


***
# Participants
* [cstrnull00](https://github.com/cstrnull00)
* [seong0929](https://github.com/seong0929)
* [ruru14](https://github.com/ruru14)
* [AzureSoda](https://github.com/AzureSoda)
* [KimDa99](https://github.com/KimDa99)
* [yoon-H](https://github.com/yoon-H)
# Date
 2022.10.02