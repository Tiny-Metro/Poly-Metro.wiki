# 노선
## 개요
인게임에서 역과 역을 이어주는 역할을 합니다.

## 기능
노선은 터치, 클릭으로 생성, 연장, 취소할 수 있습니다.

자세한 작동은 [Document : 인게임](https://github.com/Tiny-Metro/Tiny-Metro/wiki/Document:-%EC%9D%B8%EA%B2%8C%EC%9E%84) 에서 확인할 수 있습니다.

## 개발
노선은 LaneManager와 Lane 클래스에 구현되어 있습니다.
LaneManager 생성은 TinyMetroGameModeBase 에서 담당합니다.

### 생성
역을 하나 클릭/터치할 때마다 AddSelectedStations로 SelectedStations 배열에 역을 추가합니다.

IsPlacementValid 변수로 노선 연장/축소 와 생성을 구분합니다.

IsPlacementValid 이 false면 노선 생성으로 SelectedStations에 역이 2개가 되면 CreatingNewLane함수를 불러 새로운 노선을 생성하고, SelectedStations를 초기화합니다.

새로 생긴 노선에는 열차 아이템이 있으면 Lane의 SpawnTrain함수로 열차를 하나 스폰합니다.

### 경로 계산

### 연장 / 축소
노선의 양쪽 핸들을 클릭/터치하면 이벤트로 LaneManager의 IsPlacementValid 변수를 true로 만듭니다.

그리고 Is Start/End Handle Editing 변수를 true로 만듭니다.

이 상태에서 SelectedStations에 역이 추가되면 해당 Lane의 ExtendLane함수를 불러오고, SelectedStations를 초기화합니다.

ExtendLane에서는 IsPlacementValid와 Is Handle Editing 변수로 AddStationStart와 AddStationEnd 둘 중 하나의 함수를 불러 연장/축소를 판별합니다.

다음은 AddStationStart/End 가 선택한 역에 따라 노선의 연장 축소를 판별하는 방식입니다.
   1. 먼저 노선의 개수가 2개인지 확인합니다.
      1-1. 2개면 선택한 역이 클릭한 핸들의 반대편 끝에 해당하는지 확인합니다.
         1-1-1. 해당하면 노선을 삭제합니다.
         1-1-2. 해당하지 않으면 노선을 연장합니다.
      1-2. 2개가 아니면 2번으로 진행합니다.
   2. 다음에는 이 노선이 순환선인지 파악합니다.








### 함수
* LaneManager
   * void AddSelectedStations(class AStation* Station);
