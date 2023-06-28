# 투자미션
## 개요
RPG게임 등지에 존재하는 "퀘스트"와 유사한 시스템입니다.

유저는 은행 UI에서 투자미션을 확인 및 변경할 수 있습니다.

각각의 투자미션의 조건을 만족시키거나 이행할 경우, 지정된 보상이 지급됩니다.

## 기능
투자 미션은 유저에 의해 추가, 변경(모딩) 이 가능한 시스템입니다.

기본적인 사항은 [Document: 상점과 은행, 투자](https://github.com/Tiny-Metro/Tiny-Metro/wiki/Document:-%EC%83%81%EC%A0%90%EA%B3%BC-%EC%9D%80%ED%96%89,-%ED%88%AC%EC%9E%90#%ED%88%AC%EC%9E%90)에 서술되어 있습니다.

## 개발
투자미션은 Investment클래스에 구현되어 있습니다. (상위 클래스는 UObject입니다.)

Investment인스턴스는 Bank가 생성합니다.

생성 시, 지정된 형식의 스크립트를 로드합니다. (TODO : Investment 모딩 문서 만들기)

생성된 Investment 인스턴스는 Bank UI의 Investment Slot에 의해 참조됩니다.

Investment Slot은 Widget클래스로, 사용자의 입력과 Investment를 연결하는 역할을 합니다.

Slot을 통해 Investment를 수락할 경우, InvestmentStart함수가 호출됩니다. 이 때, 초기 상태를 기록합니다.

Investment의 진행은 두 가지 방향으로 이루어집니다.
1. Slot의 Tick이벤트 입니다. InvestmentProcess함수를 호출하여 상태를 점검합니다.
2. 미션의 기간이 다 되었을 때, InvestmentFinish함수를 호출하여 상태를 점검합니다.

반환하는 상태는 Success, Process, Fail의 3종류입니다.

### State
Investment는 Ready, Process, Success, Fail의 4가지 상태를 가집니다.

- Ready : Investment가 준비 단계일 때의 상태입니다. Process로 전이할 수 있습니다.
- Process : Invesmtnet가 진행 단계일 때의 상태입니다. Success혹은 Fail로 전이할 수 있습니다.
- Success : Investment가 성공 단계일 때의 상태입니다. 상태 전이가 불가능합니다.
- Fail : Investment가 실패 상태일 때의 상태입니다. 상태 전이가 불가능합니다.

### Bank
Bank는 Investment를 생성합니다.

생성 시, NewObject함수가 아닌 static Investment::CreateInvestment함수를 사용합니다.

### Field
Investment의 필드는 다음과 같습니다.
- InvestmentData (UStruct) : Investment에서 유저에게 노출될 내용(주로 Text)및 제한시간을 담고 있습니다.
- InvestmentState (UEnum) : Invsetment의 State를 담고 있는 필드입니다.
- RemainTime (int) : Investment의 남은 기간을 담고 있는 필드입니다.

### Function
Investment의 함수는 다음과 같습니다.
- static UInvestment* CreateInvestment(FString ScriptFileName, UInvestmentLuaState* LuaState, UWorld* WorldContextObject)
  - Investment의 생성 함수입니다. 지정된 파일을 읽어서 Investment를 생성, 반환합니다.
- void InitInvestment()
  - Investment를 초기화합니다.
  - Investment가 생성될 때 한 번 호출됩니다.
- void ResetInvestment()
  - Investment를 초기 상태로 설정합니다.
- void InvestmentStart()
  - Investment를 시작할 때 호출되는 함수입니다.
  - Investment의 상태를 Process로 전이합니다.
  - 내부적으로는 Lua스크립트의 Start함수를 호출합니다.
- InvestmentState InvestmentProcess()
  - Investment의 상태를 점검하여 Process, Sucess, Fail의 상태를 반환합니다.
  - Slot의 Tick에 의해 호출됩니다.
  - 내부적으로는 Lua스크립트의 Process함수를 호출합니다.
- InvestmentState InvestmentFinish()
  - Investment의 상태를 점검하여 Process, Sucess, Fail의 상태를 반환합니다.
  - Investment의 기한이 다 되었을 때 호출됩니다.
  - 내부적으로는 Lua스크립트의 Finish함수를 호출합니다.
- void InvestmentSuccess()
  - Investment가 Success상태일 때 호출됩니다.
  - 성공 시 보상을 지급합니다.
  - 내부적으로는 Lua스크립트의 OnSuccess함수를 호출합니다.
- bool GetAppearable()
  - Investment의 출현 조건을 확인하여, 출현 가능 여부를 반환합니다.
  - 내부적으로는 Lua스크립트의 Appear함수를 호출합니다.
- void NotifyDailyTask()
  - 매 일 실행되어야 하는 작업을 수행합니다.
  - Bank의 DailyTask함수에 의해 자동 호출됩니다.




--- Below is old one ---
## 개요
RPG게임 등지에 존재하는 "퀘스트" 와 유사하다.

유저는 은행 UI에서 투자미션을 확인 및 수락할 수 있다.

각각의 투자미션은 미션의 내용과 함께 수락 시 효과, 성공 시 효과, 실패 시 효과를 가지고 있다.

## 기능
### UI
투자미션 UI는 은행 UI에 대출과 함께 노출된다.
### Visibility
게임에 존재하는 모든 투자미션은 한 번에 노출되지 않는다.

게임의 진행 시간에 따라 UI에 노출되는 투자미션은 1~3개로 점차 증가한다.

증가하는 주기는 게임 내 시간 기준 1주일이며, 이 때 새로운 투자미션이 생성된다.
### Refresh
게임 내 시간 1주일을 기준으로 새 투자미션이 생성된다.

이 때 노출되는 투자미션의 최대치 또한 최대 3개까지 1개 증가한다.

또한 노출된 투자미션을 모두 새로고침하는 Refresh 버튼이 추가로 존재한다.

이 버튼은 1주일에 한 번만 누를 수 있으며, 누를 시 모든 투자미션이 새 투자미션으로 교체된다.

투자미션의 생성 및 새로고침은 다음과 같은 규칙을 적용한다.
- 새 투자미션이 생성될 때, 이미 투자미션의 슬롯이 가득 차 있을 경우(3개), 가장 오래된 투자미션을 삭제한다.
- 위 과정으로 투자미션이 추가되었을 때, 완료된 (실패, 성공 무관)투자미션이 존재할 경우, 해당 투자미션을 삭제하고 새 투자미션을 생성한다.
- 투자미션의 새로고침 과정에서 현재 노출된 투자미션은 새 투자미션 선택 대상에서 제외된다.
- 모든 과정에서, 진행 중인 투자미션은 새로고침 대상에서 제외된다.
### State
투자미션은 진행 전, 진행 중, 성공, 실패의 4가지 상태가 존재한다.
- 진행 전 : 투자미션을 수락할 수 있는 상태이다. 수락 시 [수락 시 효과]가 적용되며, 진행 중 상태로 전환된다.
- 진행 중 : 투자미션을 수락한 상태이다. 투자미션의 진행 상황에 따라 성공 혹은 실패 상태로 전환된다.
- 성공 : 투자미션을 성공한 상태이다. [성공 시 효과]를 적용받고, 투자미션의 조건이 해제된다.
- 실패 : 투자미션을 실패한 상태이다. [수락 시 효과]의 투자금 등을 반환하고, [실패 시 효과]가 적용되며, 투자미션의 조건이 해제된다.
### Effect
투자미션은 각각 [조건], [수락 시 효과], [성공 시 효과], [실패 시 효과]를 가지고 있다.
- 조건 : 투자미션에서 요구하는 내용이다. 지정된 기간동안 조건을 만족할 시 미션을 성공하고, 만족하지 못했을 시 실패한다.
- 수락 시 효과 : 투자미션의 수락 시 적용되는 효과이다. 게임 내 영향을 미치는 효과와, 투자금 등이 있을 수 있다.
- 성공 시 효과 : 투자미션의 성공 시 적용되는 효과이다. 게임 내 영향을 미치는 효과와, 보상금 등이 있을 수 있다.
- 실패 시 효과 : 투자미션의 실패 시 적용되는 효과이다. 게임 내 영향을 미치는 효과와, 배상금 등이 있을 수 있다. 수락 시 효과의 투자금 또한 반환한다.

## 개발
투자미션은 Investment클래스를 이용한다. (상위클래스는 UObject이다.)

Bank UI에서 수락 시 미션을 시작한다.

Investment객체의 포인터는 UI의 슬롯에서 참조하고 있다.

UI슬롯의 Tick에서 CheckInvestmentProcess함수를 호출해서, Investment의 상태를 주기적으로 확인한다.

CheckInvestmentProcess함수는 조건 함수를 호출하여 성공, 실패 여부를 확인해서 InvestmentState를 반환한다.

반환한 InvestmentState가 Ready, Process일 경우 아무 행동도 하지 않는다.

Success혹은 Fail일 경우 성공, 실패 시 행동을 수행한다.
### Bank
모든 Investment는 Bank에서 생성한다.

생성 시에는 Investment::CreateInvestment함수를 사용한다. (static function이다.)
### Field
Investment의 필드는 다음과 같다.
- InvestmentData (UStruct) : Investment에서 유저에게 노출될 내용(주로 Text)및 제한시간을 담고있다.
- Daytime (int) : 하루의 시간을 초 단위로 담고있는 필드이다. (게임에 따라 시간이 변동될 경우를 상정했다.)
- RemainTime (int) : Investment의 남은 시간을 초 단위로 담고있는 필드이다.
- ElapseTime (int) : Investment의 경과 시간을 초 단위로 담고있는 필드이다.
- InvestmentState (UEnum) : Invsetment의 State를 담고있는 필드이다.
- AcceptAction (TFunction<void(void)>) : Investment의 수락 시 행동을 구현한 함수 포인터 필드이다.
- SuccessAction (TFunction<void(void)>) : Investment의 성공 시 행동을 구현한 함수 포인터 필드이다.
- FailAction (TFunction<void(void)>) : Investment의 실패 시 행동을 구현한 함수 포인터 필드이다.
- ConditionCheckFunction (TFunction<InvestmentState(void)>) : Investment의 조건을 검사하는 함수 포인터 필드이다.
### Function
Invesmtnet의 함수는 다음과 같다.

- static UInvestment* CreateInvestment(FInvestment Data, int32 Daytime, TFUnction<void(void)> Accept, TFUnction<void(void)> Start, TFUnction<void(void)> Fail,
  - Investment의 생성함수이다. Bank에서 호출되어 Investment를 생성한다
  - 인자로 들어온 값들은 Investment가 가져야 할 정보들 및 행동들이다.
- void SetDaytime(int32 T)
- void SetInvestmentData(FInvestmentData Data)
- void SetAcceptAction(TFunction<void(void)> Action)
- void SetSuccessAction(TFunction<void(void)> Action)
- void SetFailAction(TFunction<void(void)> Action)
- void SetStateCheckFunction(TFunction<InvestmentState(void)> Check)
  - 각각의 클래스 필드를 초기화하는 Setter함수이다.
- void InitInvestment()
  - Investment를 시작 전 상태로 되돌리는 함수이다.
  - Investment의 최초 생성, 종료 시 호출되어 이후에 다시 사용될 수 있도록 한다.
- void InvestmentStart()
  - Investment를 Processing상태로 전환시킨다.
  - Processing상태로 전환될 때, AcceptAction을 호출한다.
- FInvestmentData GetInvestmentData() const
  - InvestmentData를 반환하는 Getter함수이다.
- InvestmentState GetState() const;
  - InvestmentState를 반환하는 Getter함수이다.
- InvestmentState CheckInvestmentProcess()
  - Investment의 조건함수를 호출하여 현재 상황을 확인하는 함수이다.
  - 조건함수의 반환 여부에 따라 Investment의 성공, 실패 행동 또한 호출될 수 있다.
- void NotifyDailyTask()
  - Bank의 DailyTask함수에 의해 호출되는 0시 알림 함수이다.
  - Investment의 시간 관련 기능이 게임 시간 0시를 조건으로 하기 때문에 추가했다.