Define in Robot
```java
public static Arduino arduino;
```

Initialize in SubsystemInit()
```java
arduino = new Arduino(4);
```

Send Data
```java
arduino.sendData(2); // Send Int
```