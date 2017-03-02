## 테스트 1

__설정__

- Fused API
  - Nexus 5X, 통신사 KT
  - Interval = 1초, FastestInterval = 1초 로 설정

- Location Manager
  - Nexus 5X, 통신사 KT
  - GPS, Network 프로바이더 모두 —> minimum interval = 1초, minimum distance = 1 m 로 세팅
  - 정확한 위치를 구하는 로직은 구글 [문서](https://developer.android.com/guide/topics/location/strategies.html#BestEstimate)를 따름.

__실외__ 

- Fused API

  - USIM 사용, GPS 사용
    * 거의 1초~2초 사이로 빠르게 갱신  [log](https://github.com/brownsoo/Choosing-Android-Location-API/blob/master/logs/log-outdoor-fused-platform.txt)
    * 정확도 높음. 정확도가 보통 3 정도로 나왔습니다.

  - 모바일에서 WiFi가 연결되는 구간에서도 업데이트가 잘 이루어졌으나 정확도가 확 떨어지면서 위치가 튀기는 현상이 있습니다. [log](https://github.com/brownsoo/Choosing-Android-Location-API/blob/master/logs/log-inout-fused-transfering-net.txt)


- Location Manager

  - USIM 사용, GPS 사용
    * 거의 1초~2초 사이로 빠르게 갱신  [log](https://github.com/brownsoo/Choosing-Android-Location-API/blob/master/logs/log-outdoor-fused-platform.txt)
    * 정확도 높음
    * 위치 정확도 보통 좋았으나 특정 지역에서 fused 는 안정적인 시간간격을 유지한데 비해, 시간 간격이 들쑥날쑥 했습니다. 테스트 지역은 율동공원이었음.[log](https://github.com/brownsoo/Choosing-Android-Location-API/blob/master/logs/log-outdoor-unstable-platform.txt)
    * 위성 갯수가 빈번하게 변경되는 구간에서(아파트 건물 사이 였음) 긴 시간동안 업데이트가 안됨. [log](https://github.com/brownsoo/Choosing-Android-Location-API/blob/master/logs/log-outdoor-platform-long-term-in-mobile.txt)

  - 실내에서 외부로 이동하는 과정에서 (지하철 WiFi에 붙었다가 외부로 나오는 상황)
    * 연결된 WiFi 완전히 떨어졌다는 알림을 받기 전에, GPS 갯수가 증가하는 구간에서 긴 시간동안 업데이트 안됨. [log](https://github.com/brownsoo/Choosing-Android-Location-API/blob/master/logs/log-inout-platform-1.txt)


__실내__

- Fused API
  - Wi-Fi 연결됨
    * 거의 1 ~ 3초 간격으로 빠르게 갱신.
    * 초반에 5간격을 보일 때도 있습니다. [log](https://github.com/brownsoo/Choosing-Android-Location-API/blob/master/logs/log-indoor-fused-wifi.txt)
  - No WiFi
    * 거의 1초 간격으로 갱신
    * 위치 수신 초반에는 보통 5초 정도로 갱신

- Location Manager
  - No WiFi
    * GPS가 잡히지 상황에서 전화망에 연결되어 있음에도 업데이트가 아주 늦게 이루어지는 현상 발견 [log](https://github.com/brownsoo/Choosing-Android-Location-API/blob/master/logs/log-indoor-platform-no-gps.txt)

  - Wi-Fi 연결됨
    * 업데이트 시간간격이 컸음




*모바일 데이터 연결상태에서 LocationManager가 엉뚱한 위치를 잡는 순간 - 본인은 대웅제약 건물 근처에 있었음*

![](https://github.com/brownsoo/Choosing-Android-Location-API/blob/master/images/Screenshot-outdoor_platform-odd-position-mobile-1.png)

*WiFi 에서 LocationManager 가 엉뚱한 위치를 잡는 순간 - 본인은 대웅제약 건물 근처에 있었음* 
![](https://github.com/brownsoo/Choosing-Android-Location-API/blob/master/images/Screenshot-outdoor_platform-odd-position-wifi-1.png)

![](https://github.com/brownsoo/Choosing-Android-Location-API/blob/master/images/Screenshot-outdoor_platform-odd-position-wifi-2.png)

*WiFi 에서 LocationManager 가 업데이트를 늦게 하는 순간*

![](https://github.com/brownsoo/Choosing-Android-Location-API/blob/master/images/Screenshot_plat_long_interval_in_wifi.png)