## 기본 조작: 

마우스를 모서리에 가져가면 그 방향으로 이동

마우스 오른쪽 버튼을 눌러 회전

마우스 휠로 줌인, 줌아웃

해당 좌표로 이동하는 Jumpto 기능 
<hr>

## 값 변경

RtsCamera.h에서 값을 변경 가능합니다.

`Sensitivity 카테고리의 UPROPERTY` : 카메라의 민감도에 대한 설정

**PitchChangeRate : 피치(Pitch) 변경 빈도 (기본값: 90.0f), Y축에서의 속도가 변경됩니다.**

**YawRate : Yaw 회전 속도 (기본값: 150.0f), Z축에서의 속도가 변경됩니다., YawRate와 PitchChangeRate와 둘이 같이 마우스를 눌러 카메라를 회전시킬때 영향을 줍니다**

**PanRate : 팬 움직임 속도, 마우스를 모서리에 가져갔을 때의 이동 속도 (기본값: 50.0f)**

**ZoomRate : 줌 속도 (기본값: 10.0f)**

**ScreenEdgePanZonePercent : 화면 가장자리 팬 지역 크기, 마우스 모서리로 패닝해서 이동하는 지역의 범위 제한 (기본값: 15.0f)**

**`Bounds 카테고리의 UPROPERTY` : 카메라의 제한값에 대한 설정 **  
    ◦ MaxPitch (기본값: 335.0f) 및 MinPitch (기본값: 285.0f) : 카메라 Pitch의 최대 및 최소 각도입니다.  
    ◦ MaxZoom (기본값: 3000.0f) 및 MinZoom (기본값: 300.0f) : 줌 레벨의 최대 및 최소 제한입니다.**  