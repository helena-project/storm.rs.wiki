# Example applications #

Following subsections contain description of applications and some ideas for syntactic sugar.

## Water Saving Application ##

Embedded device is attached on a plastic pipe which is connected between the shower arm and the head. Water flows via device pipe rotating a propeller which generates current. Water flow is determined by the current generation rate e.g. propeller rotation speed.

On boot device initiates BLE, Flash, Temperature, Flow (flow sensor is basically an interrupt counter) and software interrupt which serves as a periodic timer.
On software interrupt:
1. app reads temperature and flow values, the new values are compared to old ones and if there is change a record is created and stored on flash.
2. checks if BLE is connected, if yes available records on flash are transmitted _via indicate_.

![water saving application](https://www.lucidchart.com/publicSegments/view/548f76a7-69a0-452d-b232-28530a00dc72/image.png)

____
### Android'ish Style ###
____

Application:

```java
    class WaterSaver extend TockApp implements BLEUser{
        private static ResourceManager rm;
        private byte mTemperature;
        private int mFlow;
        private SensorResource


        void onBoot(ResourceManager resourcemanager){
            this.rm = resourcemanager;
            
            rm.getResources(Platforms.Storm.Sensors.Temperature).
        }

        void onWakeUp(){

        }

        void onEnteringLP(){
        }

    }
```

### C'ish Style ###
____

```c

```
### Ideal'ish Style ###
____