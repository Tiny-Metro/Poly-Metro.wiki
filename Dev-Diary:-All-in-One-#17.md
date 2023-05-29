# Contents
- 진행 사항 보고
- 다음 회의

# In Progress
- 이재원: 모드 제작 가이드
- 김다은: 원하는 좌표에 터널과 다리 배치 기능 추가, 삭제 미구현 [[Doc] BridgeTunnel Manager 사용법](https://github.com/Tiny-Metro/Tiny-Metro/issues/204)

## UI
- 상점, 은행 탭 figma 완성
- 추가 요구 및 아이디어
  - 상점은 아이콘으로 대체 요구(카드 형식)
  - 테두리도 일관성 있게
  - 팝업창 우측이 비어있는 거 같아요
  - 가격에 구매 버튼 대체
  - 은행 탭 모노폴리 종이와 같이 대체
## [모드 제작 가이드 : 투자 미션](https://github.com/Tiny-Metro/Tiny-Metro/wiki/%EB%AA%A8%EB%93%9C-%EC%A0%9C%EC%9E%91-%EA%B0%80%EC%9D%B4%EB%93%9C-:-%ED%88%AC%EC%9E%90-%EB%AF%B8%EC%85%98) 설명
- 수정을 해야 작동 가능
  - InvestmentAppear(): 일정 확률로 출현할 투자 이벤트
  - InvestmentStart(): 투자 수락 시 시작하는 이벤트
  - InvestmentSuccess()&InvestmentFail(): 성공 실패 시 호출하는 이벤트
  - InvestmentCheck(): 상황 점검(틱마다 점검) 이벤트
- API

# TODO
- 김다은: 터널 다리 배치
- 이재원: API 구현
- 김경준: 마우스 휠로 줌인과 줌아웃
- 오성혁: 이슈 정리 및 타임 라인 정리

다음 회의 디스코드 6월 4일(일) 오후 8시

# Participants
* [cstrnull00](https://github.com/cstrnull00)
* [seong0929](https://github.com/seong0929)
* [ruru14](https://github.com/ruru14)
* [KimDa99](https://github.com/KimDa99)
* [AzureSoda](https://github.com/AzureSoda)

# Date
2023.5.29