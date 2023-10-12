# 개요
통계 기능에 대해 다룹니다

# StatisticsManager
여러 통계 항목을 관리하는 관리자 클래스입니다.<br>
이하 4개의 Statistics를 필드로 가지고 있습니다.
```
DefaultStatistics
LaneStatistics
ShopStatistics
BankStatistics
```

# DefaultStatistics
기본적인 정보를 담고 있는 통계 클래스입니다.<br>
이하 항목으로 구성되어 있습니다.
|변수 이름|타입|설명|값 접근 위치|
|-|-|-|-|
|TotalArrivePassegner|int32|누적 승객 수|TrainTemplate::AddPassenger|
|WeeklyArrivePassenger|int32|주간 승객 수|TrainTemplate::AddPassenger|
|TotalIncome|int32|누적 수입|TinyMetroPlayerState::AddIncome|
|WeeklyIncome|int32|주간 수입|TinyMetroPlayerState::AddIncome|
|TotalSpending|int32|누적 지출|TinyMetroPlayerState::AddIncome|
|WeeklySpending|int32|주간 지출|TinyMetroPlayerState::AddIncome|
|AverageComplain|float|불만도 평균|StationManager::Tick|
|ServiceStationCount|int32|운영중인 역의 수|StationManager::Tick|
|UpgradeStationCount|int32|업그레이드 된 역의 수|StationManager::Tick|

# LaneStatistics
노선의 정보를 담고 있는 통계 클래스입니다.<br>
이하 항목으로 구성되어 있습니다.
|변수 이름|타입|설명|값 접근 위치|
|-|-|-|-|
|TotalLaneCount|int32|총 노선의 수|[]<br>asdf|
|TotalModifyAndDeleteCount|int32|노선 수정 및 삭제 횟수|[]|
|Lanes|TMap<int, FLaneSeveralStatistics>|개별 노선의 정보|-|

# LaneSeveralStatistics
개별 노선의 정보를 담고 있는 통계 클래스입니다.<br>
이하 항목으로 구성되어 있습니다.
|변수 이름|타입|설명|값 접근 위치|
|-|-|-|-|
|TotalArrivePassenger|int32|누적 승객 수|Station::GetOffPassenger|
|WeeklyArrivePassenger|int32|주간 승객 수|Station::GetOffPassenger|
|TotalProfit|int32|누적 수입|Station::GetOnPassenger|
|WeeklyProfit|int32|주간 수입|Station::GetOnPassenger|
|UsingBridgeCount|int32|사용중인 다리의 수|[]|
|UsingTunnelCount|int32|사용중인 터널의 수|[]|
|TransferStationCount|int32|운영중인 환승역의 수|[]|
|ServiceStationCount|int32|운영중인 역의 수|[]|
|TotalModifyAndReduceCount|int32|노선 축소 및 연장 횟수|[]|
|AverageComplain|float|노선 불만도 평균|[]|
|ServiceTrainAndSubtrainCount|int32|운영중인 열차 및 객차의 수|TrainManager::Tick|
|IsCircularLane|bool|순환선 여부|[]|

# ShopStatistics
상점에서 구매 가능한 아이템에 관한 정보를 담고 있는 통계 클래스입니다.<br>
이하 항목으로 구성되어 있습니다.
|변수 이름|타입|설명|값 접근 위치|
|-|-|-|-|
|TotalUsingMoney|int32|누적 이용 금액|Shop::PurchaseTrain<br>Shop::PurchaseSubtrain<br>Shop::PurchaseLane<br>Shop::PurchaseTunnel<br>Shop::PurchaseBridge|
|TotalPurchaseCount|int32|누적 구매 횟수|Shop::PurchaseTrain<br>Shop::PurchaseSubtrain<br>Shop::PurchaseLane<br>Shop::PurchaseTunnel<br>Shop::PurchaseBridge|
|TrainStatistics|FTrainStatistics|동차 통계|-|
|SubtrainStatistics|FSubtrainStatistics|객차 통계|-|
|BridgeStatistics|FBridgeStatistics|다리 통계|-|
|TunnelStatistics|FTunnelStatistics|터널 통계|-|

# TrainStatistics, SubtrainStatistics
동차와 객차의 정보를 담고 있는 통계 클래스입니다.<br>
두 클래스가 가지고 있는 필드는 동일하며, 각각 동차와 객차의 수치를 다룹니다.<br>
이하 항목으로 구성되어 있습니다.
|변수 이름|타입|설명|값 접근 위치|
|-|-|-|-|
|TotalPurchaseCount|int32|구매 횟수|Shop::PurchaseTrain<br>Shop::PurchaseSubtrain|
|TotalPlacementCount|int32|배치 횟수|TrainTemplate::ServiceStart|
|TotalShiftCount|int32|이동 횟수|TrainTemplate::ServiceStart|
|TotalRetrievalCount|int32|회수 횟수|Train::DespawnTrain<br>Subtrain::DespawnTrain|
|TotalUpgradeCount|int32|업그레이드 횟수|Train::Upgrade<br>Subtrain::Upgrade|

# BridgeStatistics, TunnelStatistics
다리와 터널의 정보를 담고 있는 통계 클래스입니다.<br>
두 클래스가 가지고 있는 필드는 동일하며, 각각 다리와 터널의 수치를 다룹니다.<br>
이하 항목으로 구성되어 있습니다.
|변수 이름|타입|설명|값 접근 위치|
|-|-|-|-|
|TotalPurchaseCount|int32|구매 횟수|Shop::PurchaseBridge<br>Shop::PurchaseTunnel|
|TotalPlacementCount|int32|배치 횟수|[]|

# BankStatistics
은행에 관한 정보를 담고 있는 통계 클래스입니다.<br>
이하 항목으로 구성되어 있습니다.
|변수 이름|타입|설명|값 접근 위치|
|-|-|-|-|
|TotalUsingLoanCount|int32|대출 이용 횟수|Loan::ActivateLoan|
|TotalRepayMoney|int32|반환금 총액|Loan::Repay<br>Loan::RepayAll|
|TotalLoanMoney|int32|대출금 총액|Loan::ActivateLoan|
|TotalRepayInterestMoney|float|반환 이자 총액|Loan::Repay<br>Loan::RepayAll|