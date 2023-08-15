**현재 작성중입니다.**

# 개요
본 문서는 투자 미션의 모딩에 사용되는 스크립트 파일의 구조를 설명합니다.

# 코드 본문 (Investment.0000.lua)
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
