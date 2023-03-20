https://www.home-assistant.io/integrations/nfandroidtv




works with googleTV/chromecast 

1. get the googleTV on network reachable by HA  (can test with google cast)
1. install the app on googleTV;  Notifications for Android TV
2. install integration https://www.home-assistant.io/integrations/nfandroidtv/
3. GUI setup integration - map to IP of googleTV-device
4. setup additional integrations if you have several googleTV-deviecs



<img width="244" alt="image" src="https://user-images.githubusercontent.com/96014323/222245856-7780eaf4-700b-404a-b7a4-5dabf22fae9a.png">


usage:
```
service: notify.android_tv_loft
data:
  title: "Test messsage"
  message: "It is {{ states('sensor.loft_thp_temperature') | int }} degrees at the attic"
  data:
    duration: 10
    position: "center"
    fontsize: "max"
    transparency: "50%"
    #color: "teal"
    color: "red"
    interrupt: 0

```
