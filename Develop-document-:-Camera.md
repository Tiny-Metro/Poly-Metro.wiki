# 카메라
## 개요
카메라의 조작 방법, 값 수정 방법, 구현 사항에 대한 내용을 다룬 문서입니다.

## 기능
카메라는 아래와 같은 기능을 가지고 있습니다.
- 카메라 X, Y축 이동
- 카메라 줌 인, 줌 아웃
- 카메라 Y축 회전
- 카메라 Z축 회전
- 카메라 Z축 회전 복구
- 카메라 특정 위치 이동

## 조작법
### PC
- 카메라 X, Y축 이동
  - 키보드 WASD, 마우스 좌클릭 드래그
- 카메라 줌 인, 줌 아웃
  - 마우스 휠
- 카메라 Y축 회전
  - 키보드 R, F
- 카메라 Z축 회전
  - 키보드 Q, E
- 카메라 Z축 회전 복구
  - 마우스 좌클릭 더블 클릭
- 카메라 특정 위치 이동
  - 수동 조작으로 사용 불가합니다.

### 모바일
- 카메라 X, Y축 이동
  - 화면 한 손 드래그
- 카메라 줌 인, 줌 아웃
  - 화면 두 손 핀치 (좁히기, 늘이기)
- 카메라 회전 모드 전환
  - 화면 한 손 롱 터치로 회전 모드 전환
- 카메라 Y축 회전
  - 회전 모드일 때, 화면 한 손 드래그 (위, 아래)
- 카메라 Z축 회전
  - 회전 모드일 때, 화면 한 손 드래그 (좌, 우)
- 카메라 Z축 회전 복구
  - 화면 한 손 더블 터치
- 카메라 특정 위치 이동
  - 수동 조작으로 사용 불가합니다.

## 값 조절
각각의 기능에 대하여, 아래와 같은 값의 조정이 가능합니다.
본 문서에서 다루는 값은 TinyMetroCamera.h의 특정 카테고리에 있습니다.
또한, 모든 값은 에디터의 해당 카테고리에서 수정할 수 있습니다.
### 카메라 X, Y축 이동
- 카메라 이동 속도 조절
  - Move :: CameraMoveSpeedX, Y값 조정
- 카메라 이동 속도 조절 (PC조작 한정)
  - Project Settings - Engine - Input - Axis Mappings - Keyborad Move X, Y의 Scale값 조정
  - 해당 값 조정은 PC의 WASD조작의 속도만 변동됩니다.
### 카메라 줌 인, 줌 아웃
- 줌 인, 아웃 최소, 최대 범위
  - Zoom :: MinZoom 값 조정
  - Zoom :: MaxZoom 값 조정
- 줌 인, 아웃 속도
  - Zoom : ZoomSpeed 값 조정
### [모바일] 카메라 회전 모드 변경
- 회전 모드 진입 시간 조정
  - Input :: LongTouchInterval 값 조정
  - 해당 값의 단위는 "Seconds"입니다.
### 카메라 Y축 회전
- Y축 회전 각도 조정
  - Rotation :: MinRotationAxisY 값 조정 (아래쪽 회전 각도)
  - Rotation :: MaxRotationAxisY 값 조정 (위쪽 회전 각도)
- Y축 회전 속도 조정
  - Rotation :: CameraRotationSpeedY 값 조정
- Y축 회전 속도 조정 (PC조작 한정)
  - Project Settings - Engine - Input - Axis Mappings - Keyboard Rotation Y의 Scale 값 조정
  - 해당 값 조정은 PC의 R F조작의 속도만 변동됩니다.
### 카메라 Z축 회전
- Z축 회전 속도 조정
  - Rotation :: CameraRotationSpeedZ 값 조정
- Z축 회전 속도 조정 (PC조작 한정)
  - Project Settings - Engine - Input - Axis Mappings - Keyboard Rotation Z의 Scale 값 조정
  - 해당 값 조정은 PC의 Q E조작의 속도만 변동됩니다.
### 카메라 Z축 회전 복구
- 회전 복구 소요 시간
  - Rotation :: CameraResetSeconds 값 조정
  - 해당 값의 단위는 "Seconds"입니다.
### 카메라 특정 위치 이동
- 위치 이동 소요 시간
  - Move :: CameraAutoMoveSeconds 값 조정
  - 해당 값의 단위는 "Seconds"입니다.
