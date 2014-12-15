# Example applications #

Following subsections contain description of applications and some ideas for syntactic sugar.

## Water Saving Application ##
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