# _작성중입니다_
# SaveGame객체
## 개요
본 문서는 게임 내 저장되는 데이터를 객체 혹은 컨텐츠 단위로 정리한 문서입니다.

저장 시스템에 관한 내용은 [SaveSystem 문서](https://github.com/Tiny-Metro/Tiny-Metro/wiki/Develop-document-:-Save-System)에 기술되어 있습니다.

## GameMode

## PlayerState
환경 설정에 들어갈 값 중 일부

## Camera
- int32 CameraArmLength
  - 카메라의 Spring arm 길이 (Zoom상태)
- FVector3D CurrentLocation
  - 마지막 카메라 위치

## LaneManager

## Lane

## StationManager
- int32 NextStationId
  - 다음 생성될 역이 부여받을 Id
- bool IsPassengerSpawnEnable
  - 역에서 승객이 생성 가능한지 여부
- TArray<FStationSpawnData> StationSpawnDataArr
  - 역 생성 로그

## Station
- TArray<FPassenger> Passenger
  - 승객
- float ComplainCurrent
  - 역의 불만도
- float PassengerSpawnCurrent
  - 다음 승객 생성까지의 진행 시간
- int SpawnDay
  - 역 생성 후 경과된 시간 (단위 : 일)
- bool IsUpgrade
  - 역의 업그레이드 여부
- FStationInfo StationInfo
  - 역의 정보

## TrainManager
- int32 NextTrainId
  - 다음 생성될 열차가 부여받을 Id
- TArray<FTrainSpawnData> TrainSpawnData
  - 게임에 생성해야 하는(로드해야 하는) 동차의 정보
- TArray<FSubtrainSpawnData> SubtrainSpawnData
  - 게임에 생성해야 하는(로드해야 하는) 객차의 정보
- float CostUpgradeTrain
  - 동차의 업그레이드 비용
- float CostUpgradeSubtrain
  - 객차의 업그레이드 비

## Train
- FTrainInfo
  - 열차의 정보
- TMap<int32, FPassenger> Passenger
  - 열차에 탑승한 승객
- int32 DestinationStationId
  - 열차가 목표로 한 역의 Id
- TrainStatus Status
  - 열차의 상태 (이동, 승차, 하차)

## Subtrain
- FTrainInfo TrainInfo
  - 열차의 정보
- TMap<int32, FPassenger> Passenger
  - 열차에 탑승한 승객
- int32 OwnerTrainId
  - 객차를 소유한 동차의 Id

## Bank

## EventManager

## Shop

## Policy
- FPolicyData PolicyData
  - 현재 설정된 정책

## StatisticsManager
- FDefaultStatistics DefaultStatistics;
  - 통계 개요 항목
- FLaneStatistics LaneStatistics;
  - 통계 노선 항목
- FShopStatistics ShopStatistics;
  - 통계 상점 항목
- FBankStatistics BankStatistics;
  - 통계 은행 항목
