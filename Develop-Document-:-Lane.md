# 노선
## 개요
인게임에서 역과 역을 이어주는 역할을 합니다.

## 기능
노선은 터치, 클릭으로 생성, 연장, 취소할 수 있습니다.

자세한 내용은 [Document : 인게임](https://github.com/Tiny-Metro/Tiny-Metro/wiki/Document:-%EC%9D%B8%EA%B2%8C%EC%9E%84) 에서 확인할 수 있습니다.

## 개발
노선은 LaneManager와 Lane 클래스에 구현되어 있습니다.
LaneManager 생성은 TinyMetroGameModeBase 에서 담당합니다.

### 생성

역을 하나 클릭/터치할 때마다 AddSelectedStations로 SelectedStations 배열에 역을 추가합니다.

IsPlacementValid 변수로 노선 연장/축소 와 생성을 구분합니다.

IsPlacementValid 이 false면 노선 생성으로 SelectedStations에 역이 2개가 되면 CreatingNewLane함수를 불러 새로운 노선을 생성하고, SelectedStations를 초기화합니다.

새로 생긴 노선에는 열차 아이템이 있으면 Lane의 SpawnTrain함수로 열차를 하나 스폰합니다.

### 연장 / 축소

노선의 양쪽 핸들을 클릭/터치하면 이벤트로 LaneManager의 IsPlacementValid 변수를 true로 만듭니다.

그리고 Is Start/End Handle Editing 변수를 true로 만듭니다.

이 상태에서 SelectedStations에 역이 추가되면 해당 Lane의 ExtendLane함수를 불러오고, SelectedStations를 초기화합니다.

ExtendLane에서는 IsPlacementValid와 Is Handle Editing 변수로 AddStationStart와 AddStationEnd 둘 중 하나의 함수를 불러 연장/축소를 판별합니다.

다음은 AddStationStart/End 가 선택한 역에 따라 노선의 연장 축소를 판별하는 방식입니다.

```
   1. 먼저 노선의 개수가 2개인지 확인합니다.

      1-1. 2개면 선택한 역이 클릭한 노선 내에서 핸들의 반대편 끝에 해당하는지 확인합니다.

          1-1-1. 해당하면 노선을 삭제합니다.

          1-1-2. 해당하지 않으면 노선을 연장합니다.

      1-2. 2개가 아니면 2번으로 진행합니다.

   2. 다음에는 이 노선이 순환선인지 파악합니다.

      2-1. 순환선이면 선택한 역이 노선 내에서 핸들의 2번째로 인접한 역인지 확인합니다.

          2-1-1. 맞다면 순환선을 해제합니다.

      2-2. 순환선이 아니면 3번으로 진행합니다.

   3. 선택한 역이 클릭한 노선 내에서 핸들의 반대편 끝에 해당하는지 확인합니다.

      3-1. 맞다면 순환선으로 만듭니다.

      3-2. 아니라면 4번으로 진행합니다.

   4. 노선 내에 선택한 역이 있는지 확인합니다.

      4-1. 맞다면 해당 역까지 노선을 축소합니다.

      4-2. 아니라면 5번으로 진행합니다.

   5. 노선을 연장합니다.

```

이러한 큰 줄기에 몇 가지 조건이 더 붙습니다.

노선을 연장할 때 다리/터널 아이템 개수를 확인하고, 삭제될 노선에 열차가 있다면 지연 삭제를 예약합니다.

노선 내부에서 연장/축소 작업을 한 뒤에는 눈에 보이는 부분을 연장/축소 시킵니다.

그리고 핸들도 바뀐 노선에 맞게 조정합니다.

### 경로 계산(TODO)

### 노선 스플라인 구현(TODO)

### 다리/터널 아이템 개수 확인(TODO)

### 지연 삭제

노선 축소/삭제를 할 때 열차가 그 구간을 지나갈 때 바로 삭제된다면 문제가 발생합니다.

그래서 위의 경우 해당 구간을 삭제될 구간으로 만들고 열차가 지나가면 처리합니다.

역을 저장하는 StatonPoint 배열에서는 즉시 역을 지우고, 지우기 전 값을 따로 StationPointBeforeRemoved에 저장합니다.

그리고 지워질 역들을 StationsToBeRemoved 배열로 저장합니다.

삭제될 구간을 지나가는 열차들에겐 TrainManager의 NotifyTrainsOfRemoving 함수로 알립니다.

Lane의 Tick함수에서 FinishRemovingLane/ FinishClearing 함수를 불러 열차를 확인한 후, 없다면 축소/삭제를 진행합니다.

### 노선 모양 변경

노선을 더블 클릭하면 해당 구간은 반대로 노선 모양이 변경됩니다.

LaneArray에 있는 SplineMeshComponent에 각각 AddDynamic으로 터치, 클릭 이벤트를 추가합니다.

CheckDoubleTap, CheckDoubleClick으로 더블 클릭을 판별하고 맞다면 DoubleTapEvent 함수로 넘어가 이벤트가 일어난 메시가 있는 구간을 받습니다.

구간 양 끝에 해당하는 Station을 GetConnectedStations 함수로 찾고, 이를 CheckIsChangableLaneAppearance 함수로 넘깁니다.

이 함수에서는 모양 변경이 가능한지 파악하기 위해 BridgeTunnel 아이템의 개수, 양 끝 역을 목적지로 갖는 열차의 개수를 확인합니다.

먼저 현재 경로로의 FLanePoint들을 찾아 배치된 BridgeTunnel 아이템의 개수와 보유하고 있는 아이템 개수를 더한 값과,

새로 만들어질 경로의 FLanePoint들에 배치될 BridgeTunnel 아이템의 개수를 비교합니다.

여기서 가능하다면 열차의 개수를 확인하고 열차가 없다면 DisConnectBT를 한 뒤, ChangeLaneAppearance 함수로, 있으면 지연 변경을 진행합니다.

지연 변경은 앞서 설명한 지연 삭제와 작동 방식이 같습니다.

ChangeLaneAppearance는 새로운 경로를 LaneArray에 덮어쓰고, Spline을 만들어 새로운 메시를 연결합니다.

그리고 필요한 BridgeTunnel Item을 ConnectBT로 추가합니다.

### LaneManager
* Property
   * TMap<int32, ALane*> Lanes;
      * Lane 포인터를 저장한 배열입니다.
   * bool IsPlacementValid;
      * True면 노선의 핸들을 선택한 상태입니다.
   * FLaneSelectDelegate LaneSelectDelegate;
      * Lane을 선택했을 때 실행됩니다.
   * FLaneCancelDelegate LaneCancelDelegate;
      * Lane 선택을 취소했을 때 실행됩니다. 
   * UClass* LaneClass = nullptr;
   * bool CanAssignBridge;
   * bool CanAssignTunnel;
   * TArray<int32> NextLaneNums = {1,2,3,4,5,6,7,8};
      * 새로 생성될 Lane의 Id 리스트입니다.
   * TArray<UMaterial*> LaneMaterial;
   * TArray<FSoftObjectPath> LaneMaterialPath;
   * int32 SelectedLaneNum;
      * 현재 선택된 Lane의 Id입니다.
   * int32 UILaneNum;
      * UI에 표시될 Lane의 Id입니다.
   * TArray<class AStation*> SelectedStations;
      * 현재 선택된 역의 포인터를 담은 배열입니다.
* Function
   * int32 GetLaneCount() const;
      * Lane 개수를 받습니다.
   * int32 GetRandomLaneId() const;
   * void SetCanAssginBridge(bool AssginBridge);
   * void SetCanAssginTunnel(bool AssginTunnel);
   * void AddNextLaneNums(int32 LaneNum);
      * NextLaneNums에 LaneNum을 추가하고 정렬합니다.
   * void RemoveNextLaneNums();
      * NextLaneNums의 첫 요소를 지웁니다.
   * void RemoveDestroyedLane(int LaneNum);
   * void SetUILaneNum(int32 Num);
      * UILaneNum을 설정합니다.
   * int32 GetUILaneNum();
      * UILaneNum을 받습니다.
   * void SetSelectedLaneNum(int32 Num);
      * SelectedLaneNum을 받고 UILaneNum을 설정합니다.
   * void AddSelectedStations(class AStation* Station);
      * SelectedStations에 Station을 추가하고 조건에 따라 노선 생성, 연장, 축소 등을 결정합니다.
   * void CancelSelectedStations();
      * SelectedStations를 비웁니다.
   * class ALane* SpawnLane();
      * Lane 스폰함수입니다.
   * void CreatingNewLane();
      * 새로운 노선을 만드는 함수입니다.
   * ALane* GetLaneById(int32 LaneId);
      * LaneId로 Lane 포인터를 반환합니다.
   * void InitLaneMaterial();
   * void LaneMaterialDeferred();
   * TArray<UMaterial*> GetLaneMaterial() const;
   * int32 GetPosition(FIntPoint Start, FIntPoint End);
   * void Save();
      * LaneManager와 Lane의 정보를 저장합니다.
   * bool Load();
      * LaneManagerSaveGame으로부터 저장된 정보를 받아 정보를 넣습니다.
   * class ALane* LoadLane(int32 LaneId);
      * 각 Lane의 Load 함수를 호출합니다.
   * void CheckTransferStation();
      * 환승역을 집계해 Statistics에 저장합니다.

### Lane 함수
* PopHandle
   * Property
      * static FOnPopHandleCalled OnPopHandleCalled;
      * bool CurrentlyPoppingLane;
   * Function
      * virtual void PopHandle(bool isUp) override;
      * void OnOtherLanePopHandleCalled(bool isUp);

* 2
   * Property
      * TArray<FLanePoint> LaneArray;
      * UClass* TrainClass = nullptr;
      * USplineComponent* LaneSpline;
      * USplineComponent* ReverseSpline;
      * 
   * Function
      * 
      * 
	

* 3
   * Property
      * int32 LaneId;
      * TArray<UMaterial*> LaneMaterial;
      * FString LaneDefaultMaterialPath;
      * FString LanedHandleMeshPath
      * TArray<UMaterial*> RemoveLaneMaterial;
      * TArray<FString> RemoveLanePath
      * bool IsCircularLine = false;
      * bool AlreadyDeleted = false;
      * FTimerHandle SpawnTrainCheckTimer;
      * bool IsStartHandleEditing = false;
      * bool IsEndHandleEditing = false;
      *
      *
      *
      *

   * Function
      * 
      * 
      * 
      * 
      * 
      * 
* Lane Base Element
   * Property
      * 
      * 
      * 
   * Function
      * 
      * 
      * 
      * 
      * 
      * 


	
* 4
   * Property
      * 
      * 
      * 
   * Function
      * int32 GetLaneId() const;
      * void SetLaneId(int _LaneId);
      * void InitLaneMaterial(TArray<UMaterial*> Materials);
      * bool GetIsCircularLine() const;
      * void SetIsCircularLine(bool _Circular);
      * FLanePoint GetNearestLanePoint(FVector Location);
      * LaneDirection GetLaneShape(FVector Location);
      * bool GetAlreadyDeleted() const;
      * void SetAlreadyDeleted(bool _Delete);
      * void StopHandleEditing();
      *
      *
      *
      *
      *

	

* 5
   * Property
      * TArray<class AStation * > StationPoint;
      * TArray<FLanePoint> tmpLaneArray0;
      * TArray<FLanePoint> tmpLaneArray1; 
      * FLanePoint TmpLanePoint0;
      * FLanePoint TmpLanePoint1;
      * 
      * 
      * 
      * 
      * 
      * 
   * Function
      * void CheckStationPoint();
      * void SetBendingPoint();
      * bool FindBendingPoint(FIntPoint& TargetPoint,FIntPoint PointStart, FIntPoint PointEnd);
      * void FillLanePoint();
      * void LaneCreating();
         * virtual void LaneCreating_Implementation();
      * void InitializeNewLane();
	 * virtual void InitializeNewLane_Implementation();
      * void RemoveLane();
	 * virtual void RemoveLane_Implementation();
      * void ExtendLane(class AStation* Station);
	 * virtual void ExtendLane_Implementation(class AStation* Station);
      * 


* Delay Removing
   * Property
      * TArray <AStation*> StationsToBeRemovedAtEnd;
      * TArray <AStation*> StationsToBeRemovedAtStart;
      * TArray <AStation*> StationPointBeforeRemovedEnd;
      * TArray <AStation*> StationPointBeforeRemovedStart;
      * bool DoesStationsToBeRemovedAtStart= false;
      * bool DoesStationsToBeRemovedAtEnd = false;
      * bool DoesLaneToBeRemoved = false;
   * Function
      * void FinishRemovingLaneAtStart();
	 * virtual void FinishRemovingLaneAtStart_Implementation();
      * void FinishRemovingLaneAtEnd();
	 * virtual void FinishRemovingLaneAtEnd_Implementation();
      * void FinishClearingLane();
	 * virtual void FinishClearingLane_Implementation();
      * bool CheckTrainsByDestination(const TArray <class AStation*>& Stations);
      * void NotifyTrainsOfRemoving(const TArray <class AStation*>& Stations);
      * void ModifyStationInfoWhenRemoving(const TArray <class AStation*>& Stations);
      * TArray<class AStation*> CollectEveryStations();
      * void MarkLaneToRemoveFromStart(int32 Index);
      * void MarkLaneToRemoveFromEnd(int32 Index,int32 ExStationNum);
      * void MarkLaneToClear();
	
* Train Related
   * Property
      * 
      * 
      * 
   * Function
      * FIntPoint GetNextLocation(class ATrainTemplate* Train, FIntPoint CurLocation, TrainDirection Direction);
      * TrainDirection SetDirectionInit(class AStation* Station, FIntPoint CurLocation) const;
      * void SpawnTrain();
      * AStation* GetNextStation(AStation* CurrStation, TrainDirection Direction);


* 9
   * Function
      * void SetGridLaneStructure();
      * void AddAdjListDistance(AStation* First, AStation* Second);
      * FIntPoint GetWorldCoordinationByStationPointIndex(int32 Index);
   
	
* 10
   * Property
      * TArray<FIntPoint> PointArray;

   * Function
      * void SetLaneArray(const TArray<class AStation*>& NewStationPoint);
* 11
   * Function
      * bool HasBendingPoint(FIntPoint CurrentStation, FIntPoint NextStation);
      * bool HasBendingPoint(FIntPoint Diff);
      * FIntPoint FindBendingPoint(FIntPoint CurrentStation, FIntPoint NextStation);
      * TArray<FIntPoint> GeneratePath(const FIntPoint& Start, const FIntPoint& End);
      * void AddLanePoint(const FIntPoint& Point, bool IsStation, bool IsBendingPoint, TArray<FLanePoint>& TargetArray);
      * void AddLanePoint(const FIntPoint& Point, bool IsStation, bool IsBendingPoint, TArray<FLanePoint>& TargetArray, int32 LanePosition);

	

	

	

	
	
* 12
   * Property
      * TArray<FVector> LaneLocation;
      * double SectionLength = 100;
      * int32 EndLoop;
   * Function
      * void SetLaneLocation();
      * FVector PointToLocation(const FIntPoint& Point);
      * void ClearLanePoint();
      * void SetLaneSpline();

* 13
   * Property
      * UMaterialInterface* MeshMaterial;
      * UMaterialInterface* RemoveMeshMaterial;
      * 
   * Function
      * void SetMeshMaterial();
      * void ChangeRemoveMaterialAtIndex(int32 Index);
      * void SetSplineMeshes();
* 14
   * Property
      * UStaticMesh* LaneMesh;
      * UStaticMesh* ThroughMesh;
      * UStaticMeshComponent* StartHandle;
      * UStaticMeshComponent* EndHandle;
      * 
      * 
      * 
      * 
      * 

      * 
   * Function
      * void InitHandles();
      * void SetHandleMaterial();
      * void SetHandleTransform();
      * void SetMesh(UStaticMesh* Mesh, UStaticMesh* Through);
      * void RemoveLaneFromStart(int32 Index);
      * void ClearSplineMeshAt(int32 Index);
      * void RemoveLaneFromEnd(int32 Index, int32 ExStationNum);
      * void ExtendStart(AStation* NewStation);
      * void ExtendEnd(AStation* NewStation);
* Change Appearance
   * Property
      * int32 PressedCount =0;
      * 
      * 
   * Function
      * void ChangeLaneAppearance(TArray<FLanePoint> AddLaneArray, int32 StartIndex, int32 EndIndex);
      * void DoubleTapEvent(USplineMeshComponent* ClickedMesh);
      * void CheckIsChangableLaneAppearance(TArray<AStation*> TargetStations);
      * void CheckDoubleTap(ETouchIndex::Type FingerIndex, UPrimitiveComponent* TouchedComponent);
      * void CheckDoubleClick(UPrimitiveComponent* TouchedComponent, FKey ButtonPressed);
      * void InitPressedCountDelay(ETouchIndex::Type FingerIndex, UPrimitiveComponent* TouchedComponent);
      * void InitPressedCountDelayWithClick(UPrimitiveComponent* TouchedComponent, FKey ButtonReleased);
      * TArray<AStation*> GetConnectedStations(USplineMeshComponent* ClickedMesh);
      *
* Delay Changing Appearance
   * Property
      * TArray<AStation*> ChangeAppearanceStations;
      * TArray<TArray<FIntPoint>> CurTunnelArea;
      * TArray<TArray<FIntPoint>> CurBridgeArea;
      * TArray<FLanePoint> NewLaneArray;
      * int32 StartLaneArrayIndex;
      * int32 EndLaneArrayIndex;
      * bool AppearanceWillBeChanged = false;
   * Function
      * void InitDelayChangeAppearanceValues();
      * bool CheckTrainsByDestinationForChangeAppearance(const TArray <class AStation*>& Stations);

	
* 17
   * Property
      * 
      * 
      * 
   * Function
      * bool IsStationsValid(const TArray<class AStation*>& NewStationPoint);
      * void DisconnectBT(TArray<TArray<FIntPoint>> Area, GridType Type);
      * void ConnectBT(TArray<TArray<FIntPoint>> Area, GridType Type);
      * TArray<TArray<FIntPoint>> GetArea(const TArray<FLanePoint>& LaneBlock, GridType Type);
      * void SetArea(const TArray<FIntPoint>& Points, TArray<TArray<FIntPoint>>& AreaArray);
      * bool IsBuildble(TArray<FLanePoint>& LaneBlock);
      * TArray<TArray<FIntPoint>> GetConnectorArea(TArray<FLanePoint>& LaneBlock, GridType type);
      * int32 GetRequiredConnector(TArray<TArray<FIntPoint>>& AreaArray, GridType type);
      * ConnectorType GetConnectorType(GridType Type);
* 18
   * Property
      * 
      * 
      * 
   * Function
      * TArray<FLanePoint> GetLanePath(AStation* StartStation, AStation* EndStation);
      * TArray<FLanePoint> GetLanePathByPoint(FIntPoint StartStation, FIntPoint EndStation);
      * void GetLaneArrays(FIntPoint StartStationCoord, FIntPoint AddedStationCoord, TArray<FLanePoint>& PreLaneArray);
      * void SetMeshByIndex(int32 StartIndex, int32 LastIndex);
      * void SetSplineMeshComponent(USplineMeshComponent* SplineMeshComponent, UStaticMesh* SplineMesh, int32 Index, int32 Pos);
      * void SetSplineMeshComponent(FVector StartPos, FVector StartTangent, FVector EndPos, FVector EndTangent, int32 Index, int32 Pos);
      * FVector LineIntersection(FVector A, FVector B, FVector C, FVector D);
      * float CalculateOffset(int32 LanePosition);
      * FVector CalculateLineDirection(FVector Vector1, FVector Vector2);
      * FVector CalculatePerpendicular(FVector LineDirection, float Offset, float off);
      * FVector ChangePerpendicularToStandard(FVector Perpendicular);
      * void UpdateLocationAndSpline();
      * void GetLaneArray(const TArray<class AStation*>& NewStationPoint, TArray<FLanePoint>& PreLaneArray);
	
* 19
   * Property
      * 
      * 
      * 
   * Function
      * bool CheckExtendable(FIntPoint StartingStationCoordinate, FIntPoint AddedStationCoordinate);
      * void InitLaneSpline();
      * 
      * 
      * 
      * 
	
	
* Save & Load
   * Property
      * bool HasSaveFile = false;
   * Function
      * void Save();
      * bool Load();
      * void SpawnLaneMesh();
      * void SetHasSaveFile(bool hasSave);
	
* 21
   * Property
      * 
      * 
      * 
   * Function
      * void SubTotalLaneCount();
      * void AddTotalModifyAndDeleteCount();
      * void AddModifyAndReduceCountInEachLane();
      * void AddServiceStationCount(int32 Num)
      * void SubServiceStationCount(int32 Num);
      * float GetStationComplainAverage();
      * 
      * 
      * 
      * 
      * 
protected: //Statistics
	UFUNCTION(BlueprintCallable)
	

	UFUNCTION(BlueprintCallable)
	

	UFUNCTION(BlueprintCallable)
	

	UFUNCTION(BlueprintCallable)
	;

	UFUNCTION(BlueprintCallable)
	

	UFUNCTION(BlueprintCallable)
	

	
	UFUNCTION(BlueprintCallable) // Lane Deleted
	void InitializeCurrentLaneStatics();

	UFUNCTION(BlueprintCallable)
	void UpdateUsingConnector();

	UPROPERTY(BluePrintReadWrite, EditAnyWhere)
	int32 UsingBridgeCount;

	UPROPERTY(BluePrintReadWrite, EditAnyWhere)
	int32 UsingTunnelCount;


