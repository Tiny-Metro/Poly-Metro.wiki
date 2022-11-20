# Contents
* 진행 상황 보고 및 차주 계획 보고
* 개인 개발 내역 보고 및 피드백
* Test 환경 설정

# In Progress
* 진행 상황
  * [cstrnull00](https://github.com/cstrnull00) & [seong0929](https://github.com/seong0929)
    * Discussions [#15](https://github.com/Tiny-Metro/Tiny-Metro/discussions/15), [#16](https://github.com/Tiny-Metro/Tiny-Metro/discussions/16), [#17](https://github.com/Tiny-Metro/Tiny-Metro/discussions/17), [#18](https://github.com/Tiny-Metro/Tiny-Metro/discussions/18), [#20](https://github.com/Tiny-Metro/Tiny-Metro/discussions/20) 대응
  * [ruru14](https://github.com/ruru14) : GridGenerator, GridBuilder, StationBuilder 테스트 환경 세팅
  * [yoon-H](https://github.com/yoon-H) : 노선 연결 알고리즘 구상
  * [KimDa99](https://github.com/KimDa99) : 노선 연결 시 마우스 커서 따라 움직임 구현

<details>
<summary>노선 연결</summary>
    

* 드래그 연결
    * 직접 드래그한 지점에 역이 있어야 연결
      * 그냥 노선이 겹쳐지면 연결 X
    
         **→ click 위치가 지나가면 역 연결**
    
    * 실루엣에서 역으로 연결되면 노선 표현에 조정이 있음.
        
        **→ 그리드를 따라 그린다.**
        
        **→ 실루엣은 다르게.**
        
        **→ 간선 최소 경로 → 알고리즘 넣어주기**
        
    * 연결이 취소된 곳에 열차가 있으면 회색으로 만들고 열차가 지나가면 사라짐
    
       **→  노선이 변경되면 일시적으로 과거의 노선을 저장할 버퍼 필요**
    
    * 노선 실루엣이 생겼을 때 강이나 산을 지나면 터널 표시로 그 구간이 바뀐다.
    
      **→ 실루엣이 지나가는 위치도 변수에 저장해야하나?**
    
      **→ 애초에 실루엣을 다르게 저장할 건가?**
    
    * 터널, 다리 개수가 모자라면 모자라다고 표시나온다.
        *** 실루엣 그릴때도 아이템 사용이 가능하다고 인식해야함.**
        
    * 끝 점에서 드래그해서 역을 추가할 때 끝 표시가 없어지고 그냥 선으로 바뀐다.
    
      **→ 실루엣을 구분하면 표현가능**

* 45도로 꺾이게 하기
    * 꺾이는 각도는 항상 45도
        *** 그리드 대로 노선이 생기는 듯**
    * 각도 45도가 될 수 있을 때까지 직선으로 그어지고 나머지는 45도 직선으로 움직임.
        - 순서 반대로 될 수도 있음.
        
    * 점들 8개 방향으로 연결 가능하게.
        
        **→ 최소 경로로 연결하면 됨 ⇒ 실루엣은 다르게**
        
        * 실루엣
            
           ** → 그어진 직선에서 다른 축으로 벗어나는 정도를 계산해서 **
            
            **→ 45도 되는 점을 얻어 보여준다.**
            
            * 고민할 점
     
                **→ 그리는 방법?**
                
* 중간 노선
    * 끝 부분이 아닌 노선의 중간을 드래그 해도 붙는다.
        
       **→ insert로 넣어주기(노선 생성 방식에 따라)**
        
    * 중간 노선 경로 바꾸면(역 상관없이) 모양이 변한다
        * 손을 뗀 부분의 점을 경유하도록 노선 설정하는 것.
            * 똑같은 최소 경로일 때만 바꿀 수 있음.
                
               **→ 다익스트라**
                
        * 양쪽에서 45도로 꺾여야 한다.
            
           **→ 두 점 일 때와 3점일 때로 나눠서 처리하기**



</details>
  

* 차주 계획
  * [cstrnull00](https://github.com/cstrnull00) & [seong0929](https://github.com/seong0929)
    * Test 환경에서 역 생성 테스트
    * Unreal 내장 landscape tool로 지형 생성 프로토타입
    * 열차 등 Asset 탐색
  * [ruru14](https://github.com/ruru14) : 승객 생성과 불만도 시스템 구현
  * [yoon-H](https://github.com/yoon-H) : 노선 연결 알고리즘 구상
  * [KimDa99](https://github.com/KimDa99) : 노선 연결 시 마우스 커서 따라 움직임 구현
  * [AzureSoda](https://github.com/AzureSoda) : [Discussion #16](https://github.com/Tiny-Metro/Tiny-Metro/discussions/16)에 따라 카메라 이동 구현

***
# Participants
* [cstrnull00](https://github.com/cstrnull00)
* [seong0929](https://github.com/seong0929)
* [ruru14](https://github.com/ruru14)
* [AzureSoda](https://github.com/AzureSoda)
* [KimDa99](https://github.com/KimDa99)
* [yoon-H](https://github.com/yoon-H)
# Date
 2022.11.20.