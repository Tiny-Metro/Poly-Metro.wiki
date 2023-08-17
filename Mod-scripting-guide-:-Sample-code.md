# 개요
본 문서는 Lua스크립팅에 도움이 될 수 있는, 몇 가지의 예제를 서술하고 있습니다.

# 조건문
## 특정 값을 검사하기
```
function Process()
    timestamp = GetTimestamp()
    if timestamp.Date > 5 then
        return success
    elseif timestamp.Date < 2 then
        return fail
    else
        return continue
    end
end
```
조건문을 사용하는 예제 코드입니다.<br>
위 코드를 투자 미션에 적용할 경우 다음과 같은 조건이 충족됩니다.<br>
- 현재 날짜가 5일을 넘었을 경우 투자 미션이 성공합니다.
- 현재 날짜가 2일을 넘지 못 했을 경우 투자 미션이 실패합니다.
- 그 외의 경우 투자 미션을 계속 진행합니다.

# 랜덤 함수
## 텍스트 여러 종류로 나누기
```
-- Event data
function EventData()
    Data = {}
    Data[0] = {}
    Data[0].title = '테스트1'
    Data[0].flavor_text = '플레이버 텍스트 1'
    Data[0].message = '첫번째 테스트입니다. 사양이 갑자기 바뀌어서 곤란해졌습니다.'
    Data[0].period = 1
    
    Data[1] = {}
    Data[1].title = '테스트2'
    Data[1].flavor_text = '플레이버 텍스트 2'
    Data[1].message = '두번째 테스트입니다. 메시지가 많아지면 어찌될까 걱정됩니다.'
    Data[1].period = 2

    Data[2] = {}
    Data[2].title = '테스트3'
    Data[2].flavor_text = '플레이버 텍스트 3'
    Data[2].message = '세번째 테스트라고 쓰면 뭔가 형식이 정해진 느낌이 듭니다.'
    Data[2].period = 3

    Data[3] = {}
    Data[3].title = '테스트4'
    Data[3].flavor_text = '플레이버 텍스트 4'
    Data[3].message = '네번째밖에 안 썼는데 벌써부터 노가다 느낌이 심해졌습니다.'
    Data[3].period = 4

    Data[4] = {}
    Data[4].title = '테스트5'
    Data[4].flavor_text = '플레이버 텍스트 5'
    Data[4].message = '다섯번째만 하면 테스트는 어느정도 할 만 할 것 같습니다.'
    Data[4].period = 5

    math.randomseed(os.time())
    idx = math.random(0, 4)
    return Data[idx]
end
```
메시지와 타이틀을 여러 종류 추가하고, 그 중 랜덤한 한 개의 텍스트가 출력되게 만드는 방법입니다.<br>