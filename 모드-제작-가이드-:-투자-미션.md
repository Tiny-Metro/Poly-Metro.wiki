# 개요
투자 미션은 은행에서 이용할 수 있는 컨텐츠입니다.<br>
기본적인 맥락은 여러 게임 장르에서 등장하는 "퀘스트"와 유사합니다.<br>
구현 및 상세한 내용은 ([Develop document : Investment](https://github.com/Tiny-Metro/Tiny-Metro/wiki/Develop-document-:-Investment))를 참조해주세요.<br>
본 문서는 투자 미션을 추가하는 방법에 대한 가이드라인을 제공합니다.<br>

***

# 미션 만들기
## 1. 파일 추가하기
한 개의 투자 미션은 한 개의 파일로 구성되어 있습니다.<br>
투자 미션의 파일이 위치한 경로는 다음과 같습니다.

> 게임 설치 폴더/Content/Script/Investment/

해당 경로에 추가하는 투자 미션의 파일명은 다음과 같은 규칙을 따라야 합니다.<br>
> Investment.{ID}.lua

해당 파일 명의 ID는 0이 아닌 숫자로 시작하는, 4자리의 숫자여야만 합니다. (1000~9999사이의 값)<br>

***

## 2. 구조 살펴보기
투자 미션은 Lua 코드를 스크립팅 하는 것으로 구현할 수 있습니다.<br>
스크립트의 구조를 살펴보도록 하겠습니다.<br>
```
Data = {}
Data.title = 'Title'
Data.content = 'ContentDescription'
Data.time_require = -1
Data.require_message = 'RequireMessage'
Data.accept_message = 'AcceptEffectMessage'
Data.award_message = 'SuccessEffectMessage'
Data.reward_message = 'FailEffectMessage'

--Investment appearance condition
function InvestmentAppear()
    return true
end

--Action when investment start
function InvestmentStart()
end

--Action when investment success
function InvestmentSuccess()
end

--Action when investment fail
function InvestmentFail()
end

--Investment condition check (success or fail)
--Don't need to check for time require
function InvestmentCheck()
end

return Data
```
위 스크립트는 **Investment.0000.lua**파일의 코드입니다.<br>
이후 참조에 용이하도록, 샘플의 목적으로 배치했습니다.<br>
기본적으로 투자 미션은 위 스크립트를 수정, 추가하는 것으로 구현됩니다.<br>
각 스크립트를 조금 더 작게 나누어 살펴보도록 하겠습니다.

### 2.1 Data
스크립트 중 Data 파트입니다.
```
Data = {}
Data.title = 'Title'
Data.content = 'ContentDescription'
Data.time_require = -1
Data.require_message = 'RequireMessage'
Data.accept_message = 'AcceptEffectMessage'
Data.award_message = 'SuccessEffectMessage'
Data.reward_message = 'FailEffectMessage'

return Data
```
Data의 각 속성은 UI에 표시되는 메시지와 동일합니다.<br>
* Data.title
  * 투자 미션의 제목입니다.
* Data.content
  * 투자 미션의 플레이버 텍스트 입니다.
* Data.time_require
  * 투자 미션의 시간 제한입니다. (단위는 Day입니다.)
* Data.require_message
  * 투자 미션의 조건을 요약한 텍스트 입니다.
* Data.accept_message
  * 투자 미션을 수락 시 발동하는 효과를 설명하는 텍스트 입니다.
* Data.award_message
  * 투자 미션의 성공 시 발동하는 효과를 설명하는 텍스트 입니다.
* Data.reward_message
  * 투자 미션의 실패 시 발동하는 효과를 설명하는 텍스트 입니다.

위 속성들과 텍스트는 UI에 노출되는 설명이며, 실제 기능과는 무관합니다.<br>
위 설명들에 맞춰 아래 함수들을 구현해야 투자 미션의 추가가 완료됩니다.

### 2.2 function
투자 미션의 각 기능은 function내부를 채우는 것으로 구현할 수 있습니다.<br>
```
--Investment appearance condition
function InvestmentAppear()
    return true
end

--Action when investment start
function InvestmentStart()
end

--Action when investment success
function InvestmentSuccess()
end

--Action when investment fail
function InvestmentFail()
end

--Investment condition check (success or fail)
--Don't need to check for time require
function InvestmentCheck()
end
```
각각의 함수는 다음과 같은 기능을 수행합니다.<br>
* function InvestmentAppear
  * 출현 조건이 있는 미션의 경우, 해당 함수를 통해 조건을 구현할 수 있습니다.
* function InvestmentStart
  * 미션의 시작 시 발동하는 효과를 구현할 수 있는 함수입니다.
* function InvestmentSuccess
  * 미션의 성공 시 발동하는 효과를 구현할 수 있는 함수입니다.
* function InvestmentFail
  * 미션의 실패 시 발동하는 효과를 구현할 수 있는 함수입니다.
* function InvestmentCheck
  * 미션의 성공, 실패 여부를 검사하는 함수입니다.
  * 시간 제한에 따른 성공, 실패 여부는 구현이 불필요합니다. (외부에 구현되어 있습니다.)

***

## 3. API
PolyMetro는 모드 제작에 사용될 수 있는 여러 함수들을 제공합니다.<br>
게임 내 컨텐츠의 카테고리에 따라, 사용할 수 있는 API는 아래와 같습니다.<br>
### Player
플레이어의 상태와 관련된 확인, 조정을 할 수 있는 함수를 제공합니다.<br>
```
void AddMoney(int)
```
지정된 값만큼의 돈이 추가됩니다.<br>
값이 음수일 경우, 돈이 감소하는 효과가 발생합니다.

***

### Policy
정책 탭의 설정 여부를 확인하거나, 조정할 수 있는 함수를 제공합니다.<br>
* Get[]함수는 설정 여부를 확인할 수 있는 함수입니다.
* Set[]함수는 설정 여부를 조정할 수 있는 함수입니다.
```
int GetServiceLevel()
void SetServiceLevel(int)
```
정책의 서비스 단계를 확인, 조정합니다. (1~5)
```
bool GetPrioritySeat()
void SetPrioritySeat(true/false)
```
정책의 노약자/임산부석 활성화 여부를 확인, 조정합니다. (true/false)
```
bool GetCCTV()
void SetCCTV(true/false)
```
정책의 CCTV 활성화 여부를 확인, 조정합니다. (true/false)
```
bool GetElevator()
void SetElevator(true/false)
```
정책의 엘리베이터 활성화 여부를 확인, 조정합니다. (true/false)
```
bool GetBicycle()
void SetBicycle(true/false)
```
정책의 자전거 탑승 활성화 여부를 확인, 조정합니다. (true/false)
```
bool GetTransfer()
void SetTransfer(true/false)
```
정책의 환승 시스템 활성화 여부를 확인, 조정합니다. (true/false)

***

### Station
역과 관련된 기능을 제공합니다.<br>
역의 ID는 역이 가지고 있는 고유한 번호이며, 0이상의 값을 가지고 있습니다.<br>
역의 ID를 요구하는 함수에 부적절한 ID가 입력될 경우 작동하지 않을 수 있습니다.<br>
역의 모양에 따른 이름은 아래의 표와 같습니다.<br>
_추가 필요 : 역의 모양에 따른 이름_<br>
```
int GetStationCount()
```
맵에 존재하는 모든 역의 갯수를 반환합니다.
```
int GetActiveStationCount()
```
맵에 존재하는 활성화된 역의 갯수를 반환합니다.
```
int GetInactiveStationCount()
```
맵에 존재하는 비활성화된 역의 갯수를 반환합니다.
```
int GetDestroyedStationCount()
```
맵에 존재하는 파괴된 역의 갯수를 반환합니다.
```
int GetTypeStationCount(Type)
```
맵에 존재하는 지정한 타입의 역의 갯수를 반환합니다.
```
int GetRandomStationId()
```
맵에 존재하는 모든 역 중, 랜덤한 한 개의 역에 대한 ID를 반환합니다.
```
int GetRandomActiveStatoinId()
```
맵에 존재하는 활성화된 역 중, 랜덤한 한 개의 역에 대한 ID를 반환합니다.
```
int GetRandomInactiveStationId()
```
맵에 존재하는 비활성화된 역 중, 랜덤한 한 개의 역에 대한 ID를 반환합니다.
```
int GetRandomDestroyedStationId()
```
맵에 존재하는 파괴된 역 중, 랜덤한 한 개의 역에 대한 ID를 반환합니다.
```
int GetRandomTypeStationId(Type)
```
맵에 존재하는 지정한 타입의 역 중, 랜덤한 한 개의 역에 대한 ID를 반환합니다.
```
void AddComplainFixedValue(int Id, int Complain)
```
지정한 ID에 해당하는 역에 지정한 수치의 불만도를 추가합니다.<br>
불만도의 값이 음수일 경우, 불만도가 하락하는 효과가 발생합니다.
```
void AddComplainByRate(int Id, float Rate)
```
지정한 ID에 해당하는 역에 지정한 수치의 불만도가 곱해집니다.<br>
지정한 수치가 1미만일 경우, 불만도가 하락하는 효과가 발생합니다.<br>
ex) Rate가 2일 경우, 불만도가 2배 증가합니다.<br>
ex) Rate가 0.5일 경우, 불만도가 절반으로 감소합니다.

***

### Passenger
승객과 관련된 기능을 제공합니다.<br>
인자로 들어가는 Type은 Station문단에 있는 역의 모양과 동일합니다.<br>
역의 모양에 따른 이름은 아래의 표와 같습니다.<br>
_추가 필요 : 역의 모양에 따른 이름_<br>
```
int GetTotalPassengerCount(Type)
int GetFreePassengerCount(Type)
int GetPaidPassengerCount(Type)
```
지금까지 생성된 승객의 숫자를 반환합니다.
```
int GetArriveTotalPassengerCount(Type)
int GetArriveFreePassengerCount(Type)
int GetArrivePaidPassengerCount(Type)
```
지금까지 목표에 도달한 승객의 숫자를 반환합니다.
```
int GetWairTotalPassengerCount(Type)
int GetWaitFreePassengerCount(Type)
int GetWaitPaidPassengerCount(Type)
```
모든 역에 대기중인 승객의 숫자를 반환합니다.
```
int GetDestroyedTotalPassengerCount(Type)
int GetDestroyedFreePassengerCount(Type)
int GetDestroyedPaidPassengerCount(Type)
```
역의 파괴에 의해 사라진 승객의 숫자를 반환합니다.
```
int GetRideTotalPassengerCount(Type)
int GetRideFreePassengerCount(Type)
int GetRidePaidPassengerCount(Type)
```
현재 열차에 탑승중인 승객의 숫자를 반환합니다.

위 함수들의 값은 입력한 Type에 따라 달라집니다. Type이 None일 경우 모든 Type을 계산합니다.<br>
함수의 이름에 따라 모든 승객(Total), 무료 승객(Free), 유료 승객(Paid)으로 구분됩니다.<br>

```
float GetPassengerSpawnSpeed(Type)
```
입력한 Type에 해당하는 종류의 역에 대한, 승객의 생성 속도를 반환합니다.<br>
단위는 초(Second)입니다.<br>
```
float GetPassengerSpawnProbability(Type)
```
입력한 Type에 해당하는 종류의 역에 대한, 승객의 생성 확률을 반환합니다.<br>
```
float GetFreePassengerSpawnProbability(Type)
```
입력한 Type에 해당하는 종류의 역에 대한, 무료 승객의 생성 확률을 반환합니다.<br>
```
void AddPassengerSpawnSpeed(float Rate, Type, {Optional}int Day)
void MultiplePassengerSpawnSpeed(float Rate, Type, {Optional}int Day)
void SetPassengerSpawnSpeed(float Rate, Type)
```
입력한 Type에 해당하는 종류의 역에 대한, 승객의 생성 속도를 변화시킵니다.<br>
Type이 None일 경우 모든 역에 대해 적용됩니다.<br>
Day를 지정할 경우, 지정한 기간에 한하여 수치가 반영됩니다.<br>
Add는 기존의 값에 Rate만큼의 수치를 더합니다.<br>
Multiple은 기존의 값에 Rate만큼의 수치를 곱합니다.<br>
Set은 기존의 값을 무시하고 Rate만큼의 수치로 변화시킵니다.<br>
단위는 초(Second)입니다.<br>
```
void AddPassengerSpawnProbability(float Rate, Type, {Optional}int Day)
void MultiplePassengerSpawnProbability(float Rate, Type, {Optional}int Day)
void SetPassengerSpawnProbability(float Rate, Type)
```
입력한 Type에 해당하는 종류의 역에 대한, 승객의 생성 확률을 변화시킵니다.<br>
Type이 None일 경우 모든 역에 대해 적용됩니다.<br>
Day를 지정할 경우, 지정한 기간에 한하여 수치가 반영됩니다.<br>
Add는 기존의 값에 Rate만큼의 수치를 더합니다.<br>
Multiple은 기존의 값에 Rate만큼의 수치를 곱합니다.<br>
Set은 기존의 값을 무시하고 Rate만큼의 수치로 변화시킵니다.<br>
```
void AddFreePassengerSpawnProbability(float Rate, Type, {Optional}int Day)
void MultipleFreePassengerSpawnProbability(float Rate, Type, {Optional}int Day)
void SetFreePassengerSpawnProbability(float Rate, Type)
```
입력한 Type에 해당하는 종류의 역에 대한, 무료 승객의 생성 확률을 변화시킵니다.<br>
Type이 None일 경우 모든 역에 대해 적용됩니다.<br>
Day를 지정할 경우, 지정한 기간에 한하여 수치가 반영됩니다.<br>
Add는 기존의 값에 Rate만큼의 수치를 더합니다.<br>
Multiple은 기존의 값에 Rate만큼의 수치를 곱합니다.<br>
Set은 기존의 값을 무시하고 Rate만큼의 수치로 변화시킵니다.<br>

***

### Lane
노선과 관련된 기능을 제공합니다.<br>
```
int GetLaneCount()
```
운행중인 노선의 갯수를 반환합니다.
```
int GetRandomLaneId()
```
운행중인 노선 중, 랜덤한 한 개의 노선에 대한 ID를 반환합니다.

***

### Train
열차와 관련된 기능을 제공합니다.<br>
```
int GetTrainCount()
int GetUpgradeTrainCount()
```
운행중인 모든 (업그레이드 된) 동차, 객차의 갯수를 반환합니다.
```
int GetMainTrainCount()
int GetUpgradeMainTrainCount()
```
운행중인 모든 (업그레이드 된) 동차의 갯수를 반환합니다.
```
int GetSubTrainCount()
int GetUpgradeSubTrainCount()
```
운행중인 모든 (업그레이드 된) 객차의 갯수를 반환합니다.
```
int GetTrainCountByLane(Id)
int GetUpgradeTrainCountByLane(Id)
```
지정한 ID에 해당하는 노선에 운행중인 모든 (업그레이드 된) 동차, 객차의 갯수를 반환합니다.
```
int GetMainTrainCountByLane(Id)
int GetUpgradeMainTrainCountByLane(Id)
```
지정한 ID에 해당하는 노선에 운행중인 모든 (업그레이드 된) 동차의 갯수를 반환합니다.
```
int GetSubTrainCountByLane(Id)
int GetUpgradeSubTrainCountByLane(Id)
```
지정한 ID에 해당하는 노선에 운행중인 모든 (업그레이드 된) 객차의 갯수를 반환합니다.