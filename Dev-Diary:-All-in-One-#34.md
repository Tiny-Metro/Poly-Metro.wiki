# Contents
- 진행 사항 보고
- 다음 회의

# In Progress
- 기획팀
  - 김도현: Readme.md 정리중
  - 오성혁: [lua 수정 디스커션](https://github.com/Tiny-Metro/Tiny-Metro/discussions/307) 및 테스트
- 이재원: develop에서 게임 플레이 가능하도록 빌드(모바일 환경 포함, 단 게임 오버는 메세지로 등장), 저장(이벤트 및 투자는 완성이 덜 되어 있어 기능 추가하지 않음), 서울 맵 버그 수정, 플레이 스타트 위치 변경
- 김다은: [sky 조정](https://github.com/Tiny-Metro/Tiny-Metro/issues/317)
- 한윤재: UI 보완 및 머지, 레인과 레인 매니저 코드 리팩토링

## 논의
- Readme.md에 올릴 이미지 추가 예정(디렉토리에 추가), etc를 개발과 기획 과정으로 분리(상단은 플레이 유저를 위한, 하단은 포폴을 보는 사람들을 위한)
- 카메라 시작의 startporint의 position의 z 좌표가 250, 만약 그대로 오류가 있다면 save 파일 삭제
- 레인 버그
  - 레인 문자 삭제, 레인이 구매하기 이전까지는 회색, 사용 가능한 레인만 색이 보이게
  - 레인 연결 시 디폴트 상황에서 다음 레인 연결이 되어야 하는 데 디폭트 레인이 연결됨.
- UI 버그
- 메인화면과 설정 UI 부족
- 추석

# TODO
- 기획팀: 데이터 수치 액셀로 정리
  - 김도현: 파일 정리
  - 오성혁: lua 수정
  - 김경준: QA
- 이재원: 치트 코드 수정, 이벤트와 투자 미션 코드 점검
- 김다은: 인게임 HUD
- 한윤재: 버그 수정 및 문서화

다음 회의 투표로 결정
# Participants
* [cstrnull00](https://github.com/cstrnull00)
* [seong0929](https://github.com/seong0929)
* [ruru14](https://github.com/ruru14)
* [KimDa99](https://github.com/KimDa99)
* [yoon-H](https://github.com/yoon-H)
* [AzureSoda](https://github.com/AzureSoda)

# Date
2023.09.26