## 테스트 2

__설정__

- Fused API
  - LG-F800K, 통신사 Hello Mobile KT망
  - Interval = 1초, FastestInterval = 1초 로 설정


__실외__ 


- No Wi-Fi
  * 거의 1초~2초 사이로 빠르게 갱신  [log](https://github.com/brownsoo/Choosing-Android-Location-API/blob/master/logs/log-F800K-fused-mobile.txt)
  * fastestInterval, Interval 을 500ms, 300ms로 조정해도 비슷한 시간 간격을 보였습니다.
  * 정확도 높음. 정확도가 보통 3 정도로 나왔습니다.

- 외부에서 내부로 들어와서 엘리베이터를 탐.
  * No WiFi로 계속 유지
  * 거의 1 ~ 3초 간격으로 빠르게 갱신.
  * 사용되는 GPS 갯수가 급격히 떨어지며 정확도 수치도 크게 떨어졌습니다. [log](https://github.com/brownsoo/Choosing-Android-Location-API/blob/master/logs/log-F800K-inout-fused-mobile.txt)
  * 그럼에도, 5미터 미만의 위치 변동을 보이며 안정적인 데이터를 보여주었습니다.

- 실내에서 위치를 켜서 외부로 이동 [log](https://github.com/brownsoo/Choosing-Android-Location-API/blob/master/logs/log-F800K-unstable-wifi-positions.txt)
  * WiFi 켜 놓음.
  * WiFi 에 연결되어 있다가 통신망으로 바뀌었는데,
  * WiFi 에서 위치값이 현재위치 주변으로 30 미터 이상 튀는 현상을 보였으며, Mobile 데이터망으로 바뀌고 나서는 안정적인 모습을 보였습니다. 네트워크 프로바이더 갯수가 변경되는 구간이기도 하지만, 결국 GPS가 없는 곳에서 있는 곳으로 이동하는 경우로 볼 수 있습니다. GPS 사용 갯수가 많을 수록 높은 정확도를 보여준다고 볼 수 있습니다.


  __실내__

  - No Wi-Fi
    * 모바일 데이터만 연결된 상태에서 앱을 처음 실행한 경우, 초반에 정확도 수치가 1600 이 나오기도 했습니다. [log](https://github.com/brownsoo/Choosing-Android-Location-API/blob/master/log-F800K-accuracy-1600.txt)


*총 32개의 GPS에서 16개를 사용하는 상황 - 정확하고 업데이트 간격도 좋음*

![](https://github.com/brownsoo/Choosing-Android-Location-API/blob/master/images/Screenshot_F800K-good-accuracy-many-gps.png)

*Accuracy 값이 1600인 경우*

![](https://github.com/brownsoo/Choosing-Android-Location-API/blob/master/images/Screenshot_F800K-accuracy-1600.png) 
