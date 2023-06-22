# StationManager
BeginPlay시, 초기 정보를 불러오는 방식으로 구현
불러온 초기 정보로 값 초기화 및 역 생성

저장이 필요한 정보
- Station의 좌표, 타입, ID (그 외의 정보는 Station에서 별도 로드)
- 현재까지 진행된 Station Spawn에 대한 Tick값
- 기타 통계값 (차후 정리)

# Station
생성 시 부여된 ID값을 통해 정보를 불러오는 방식으로 구현

저장이 필요한 정보
(차후 정리)