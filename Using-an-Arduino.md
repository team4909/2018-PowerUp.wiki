Define in Robot
```java
public static Arduino arduino;
```

Initialize in SubsystemInit()
```
arduino = new Arduino(4);
```

Send Data
```
arduino.sendData(2); // Send Int
```