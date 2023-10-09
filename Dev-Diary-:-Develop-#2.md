# Contents
- 모바일(안드로이드) 환경 세팅

# InProgress
## 사전 준비
설치 및 버전 준비
- Android debug bridge (ADB) 1.0.41
- Android studio 4.0
- Java 1.8.0_371
- Android sdk 30.0.3
- Android ndk r21e
- PC와 모바일 기기 연결 케이블

## 환경 세팅
- 안드로이드 개발자 모드 on, 개발자 옵션에서 usb 디버깅도 on
- 핸드폰(안드로이드)과 컴퓨터와 연결, "핸드폰 rsa 허용"(보안 허가)
- cmd창에 "adb devices"로 연결 확인(?????????? device가 나와야 함)
  - 완료 후 cmd창을 꺼도 무관
- 탐색기에서 "%NDKROOT%"를 검색
- 안드로이드 스튜디오의 설정에서 sdk tool탭에서 sdk 30.0.3, 29.0.2, 28.0.3, 24.0.0, ndk는 25.2.9, 24.0.8, 21.4.7, 21.1.6, android sdk command-line은 9.0미만 전부, command line tools는 Cmake 3.10.2 을 설치
- 내 컴퓨터 우클릭 설정 > 고급 시스템 설정 > 고급 > 환경 변수에서 사용자 변수에 변수 이름으로 ANDROID_HOME, 경로를 "(전략)\Local\Android\Sdk"로 추가, 변수 이름을 NDKROOT로, 경로를 "(전략)\Local\Android\Sdk\ndk" 추가
- 언리얼 엔진 현 프로젝트에서 프로젝트 세팅 > 플랫폼 > 안드로이드에서 minimum sdk level을 24, target sdk level을 33으로 설정, Bulid의 support Vulkan 체크, 플랫폼 > 안드로이드 sdk에서 "location Android SDK"와 "location Android NDK"에 각각 환경변수 부여 후 SDK API level을 matchndk, NDK API level을 android-24로 설정
- project-TargetHardware을 안드로이드로 설정 후 restart
   - 오류 시 "adb start-server"
- binaries, deriveddatacache, intermediate, tinymetro.sln 파일 삭제 후, 프로젝트 우클릭 "Generate visual studio project files" 클릭
  - 오류 시 plugins의 LuaMachine을 삭제 후, [LuaMachine](https://github.com/rdeioris/LuaMachine/releases)을 설치 후 대체
- 언리얼 엔진 서울 레벨 불러온 후 play 옆 Platforms > Quick Launch > [연결된 안드로이드 디바이스 이름] 버튼 클릭
- 대략 5분 소요 후 앱이 생성된 후 실행 가능

## 실행 이후
- PlayerStart의 arm을 100으로 조정

***
# Participants
* [ruru14](https://github.com/ruru14)
* [yoon-H](https://github.com/yoon-H)
* [KimDa99](https://github.com/KimDa99)
* [AzureSoda](https://github.com/AzureSoda)
* [seong0929](https://github.com/seong0929)

# Date
 2023.9.15