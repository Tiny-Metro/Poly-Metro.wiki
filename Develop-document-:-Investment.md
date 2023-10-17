# 개요
RPG게임 등지에 존재하는 "퀘스트"와 유사한 시스템입니다.

유저는 은행 UI에서 투자미션을 확인 및 변경할 수 있습니다.

각각의 투자미션의 조건을 만족시키거나 이행할 경우, 지정된 보상이 지급됩니다.

# 기능
투자 미션은 유저에 의해 추가, 변경(모딩) 이 가능한 시스템입니다.

기본적인 사항은 [Document: 상점과 은행, 투자](https://github.com/Tiny-Metro/Tiny-Metro/wiki/Document:-%EC%83%81%EC%A0%90%EA%B3%BC-%EC%9D%80%ED%96%89,-%ED%88%AC%EC%9E%90#%ED%88%AC%EC%9E%90)에 서술되어 있습니다.

투자 미션은 크게 InvestmentManager, Investment로 구성되어 있습니다.

# InvestmentManager
##역할
Investment를 관리하는 역할을 수행합니다.<br>
InvestmentManager는 게임이 시작될 때, 스크립트 파일을 읽어 Investment 객체를 생성합니다.<br>
<br>
이 후 게임의 진행에 따라 유저에게 보여줄 Investment의 종류를 변경하는 역할을 주로 수행합니다.
