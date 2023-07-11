# 저장 시스템

## 저장 간격

개임 내 시간 기준 일주일 간격으로 자동저장이 실행됩니다.

버튼을 눌러 수동저장을 할 수 있으며 게임을 끝낼 때 저장을 한 번 더 실행합니다.

## 저장 방법

저장할 내용을 가진 액터 각각이 USaveGame을 상속받은 하위 객체를 가집니다.

각 액터는 이 하위 객체에 저장할 변수들의 값을 넣어주고, 이 값들을 꺼내 쓰거나 저장할 Save, Load 함수를 각 액터에 필요한 기능을 넣어 만듭니다.


***


Save함수에서는 다음과 같이 SaveGameSlot을 생성합니다.

ex)

`LaneManagerSaveData = Cast<ULaneManagerSaveGame>(UGameplayStatics::CreateSaveGameObject(ULaneManagerSaveGame::StaticClass()));`

위 코드에서 LaneManagerSaveData는 USaveGame*를 상속받은 ULaneManagerSaveGame 객체입니다.

이 객체에 저장할 값을 다 넣으면, TMSaveManager 의 Save 함수를 불러옵니다.

`bool Save(class USaveGame* SaveGame, SaveActorType& SaveActor, int32 id = -1);`

첫 번째 인자는 위의 예시 코드의 ULaneManagerSaveGame와 같은 하위 객체를 넣습니다.

두 번째 인자는 Enum인 SaveActorType에서 자신의 액터를 고르고, Station이나 Lane과 같이 여러 개의 객체가 생성되는 경우에는 세 번째 인자에 id를 추가합니다.

함수를 호출하면 주어진 액터와 같은 이름으로 저장 파일이 만들어집니다. 만약 저장이 안 된다면 false를 반환합니다.

***

Save 함수를 만든 다음에는 BeginPlay에서 다음 코드를 넣어주세요.

`TMSaveManagerRef->SaveTask.AddDynamic(this, &(액터 별 Save함수))`

이렇게 바인딩하면 TMSaveManager에서 저장 시기마다 저장 함수를 불러옵니다.

***

Load 함수에서는 TMSaveManager의 다음 함수를 사용합니다.

`class USaveGame* Load(SaveActorType& SaveActor, int32 id = -1);`

Save함수의 2, 3번째 인자와 같습니다.

위 함수는 기존 저장파일을 USaveGame* 형태로 반환합니다. 만약 실패하면 nullptr을 반환합니다.

반환된 객체에서 저장된 값을 불러와 용도에 맞게 사용하면 됩니다.

## 저장 요약

1. USaveGame 상속받는 하위 객체 클래스 만들기
2. 하위 객체와 값을 주고 받는 Save, Load 함수 만들기
    - 함수 내부에는 TMSaveManager의 Save, Load 함수 넣기
3. BeginPlay에서 TMSaveManager의 SaveTask에 Save함수 바인딩하기
4. Load 함수는 적절한 때에 호출하기