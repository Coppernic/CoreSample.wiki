Power
=====

* Create a power listener

```java
private final PowerListener powerListener = new PowerListener() {
    @Override
    public void onPowerUp(RESULT res, Peripheral peripheral) {
        if (res == RESULT.OK) {
            //Peripheral is on
        } else {
            //Peripehral power status is undefined
        }
    }

    @Override
    public void onPowerDown(RESULT res, Peripheral peripheral) {
        //Peripehral is off
    }
};
```

 * Register the listener

```java
@Override
protected void onCreate(Bundle savedInstanceState) {
    PowerManager.get().registerListener(powerListener);
}
```

 * Select a peripheral according to device and power it on

```java
if (CpcOs.isCone()) {
    peripheral = ConePeripheral.FP_IB_COLOMBO_USB;
	//Could be any other enum value corresponding to your device
} else if (CpcOs.isIdPlatform()) {
    peripheral = IdPlatformPeripheral.FINGERPRINT;
	//Could be any other enum value corresponding to your device
}

peripheral.on(context);
//The the listener will be called with the result
```

 * Power off when you are done

```java
peripheral.off(context);
//The the listener will be called with the result
```

 * release resources

```java
@Override
protected void onDestroy() {
    PowerManager.get().unregisterAll();
    PowerManager.get().releaseResources();
    super.onDestroy();
}
```