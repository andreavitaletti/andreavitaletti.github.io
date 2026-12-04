# MQTT

## [MQTT Publish](https://wokwi.com/projects/479322059621271553)

<div style="height: 80vh; min-height: 500px; overflow: auto; resize: vertical; border: 1px solid #ccc;">
  <iframe src="https://wokwi.com/projects/479322059621271553" style="width: 100%; height: 100%; min-height: 900px; border: 0;" title="Wokwi simulation"></iframe>
</div>

Go to [https://testclient-cloud.mqtt.cool/](https://testclient-cloud.mqtt.cool/) connect and subscribe to **test/random**

![](img/WMQTT.png)

![](img/CMQTT.png)


!!! exercise
    Modify the code to send readings from the potentiometer by the ADC

!!! exercise
    Run the code on a real ESP32

!!! exercise
    Modify the code to recive commands on the ESP32, not simply send random numbers

## [MQTT Publish/Subscribe](https://wokwi.com/projects/367405831605855233)

<div style="height: 80vh; min-height: 500px; overflow: auto; resize: vertical; border: 1px solid #ccc;">
  <iframe src="https://wokwi.com/projects/367405831605855233" style="width: 100%; height: 100%; min-height: 900px; border: 0;" title="Wokwi simulation"></iframe>
</div>

Go to [https://testclient-cloud.mqtt.cool/](https://testclient-cloud.mqtt.cool/) connect and subscribe to **avitaletti/feeds/potentiometer** to receive the reading of the potentiometer while publish to **avitaletti/feeds/threshold** with a value from 0 to 4095 to change the value of the threshold to turn on the led

![](img/CMQTTPS.png)

!!! exercise
    Now connect two real ESP32!
