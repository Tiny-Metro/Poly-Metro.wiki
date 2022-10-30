# Summary
- 게임 저장 시스템 관련 논의

# Detail
- 저장 시스템 효율성 검증 및 방향성 논의
  - 이미 구현한 SaveGame 클래스가 있었지만, 변수 추가 이슈로 Serialization을 이용하는 클래스를 따로 구현하기로 함
  - Serialization 클래스 구현 방법 관련 논의
  - 객체 무결성 이슈 및 아래 새로운 아이디어로 잠정 중단
    - 저장할 클래스가 PlayerState등 레벨에 한개만 있어야 하는 오브젝트인데, 저장 및 로드 시 중복이 될 우려가 발생
- SaveGame 클래스 개편 논의
  - SaveGame 클래스는 저장할 변수를 일일히 추가해야 했기 때문에 사용이 꺼려졌었음
  - 멤버 변수에 std::map<FString, UObject> 형식의 변수를 추가하면 변수 추가 이슈가 해결될 것이라 판단
  - 저장될 객체를 UObject를 상속하는 클래스로 구현할 경우, map 관련 연산으로 저장 가능
  - UObject가 아닌 자료형 (int, FString 등)의 경우 추가 변수 std::map<FString, {value}>를 생성하고, 저장 시 데이터 형식 검증으로 해결 가능할 것이라 판단
- **결론적으로 SaveGame 클래스의 변수 추가 이슈를 해결해보기로 함**

# TODO
- SaveGame 클래스에 std::map<FString, UObject> 형식의 변수를 추가하여 저장이 가능한지 검증

***
# Participants
* [ruru14](https://github.com/ruru14)
* [yoon-H](https://github.com/yoon-H)
# Date
 2022.10.30