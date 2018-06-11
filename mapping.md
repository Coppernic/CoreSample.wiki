Key Mapping
===========

## Get a `KeyMapper` object

First things to do is getting a `KeyMapper` object. A connexion to a service needs to be made so getting a reference is done in an asynchronous manner. RxJava is here to help : 

```java
KeyMapper.Factory.getKeyMapperSingle(context)
                 .subscribe(new DisposableSingleObserver<KeyMapper>() {

            @Override
            public void onSuccess(KeyMapper km) {
                // you can store a reference for a later use 
                keyMapper = km;
            }

            @Override
            public void onError(Throwable e) {
                // Handle the error here
            }
        });
```

## Mapping

Mapping to a shortcut is not well supported so we won't talk about it here. 

### Prog keys

Programmable keys value are defined in `KeyDefines` class. 

#### C-One

`KeyDefines` class is in `fr.coppernic.sdk.keyremapper.cone` package

 * `KeyDefines.PROGKEY1` corresponds to programmable button 1
 * `KeyDefines.PROGKEY2` corresponds to programmable button 2
 * `KeyDefines.PROGKEY3` corresponds to programmable button 3

#### C-five

`KeyDefines` class is in `fr.coppernic.sdk.keyremapper.cfive` package

 * `KeyDefines.KEY_CODE_P1` corresponds to programmable button 1
 * `KeyDefines.KEY_CODE_P2` corresponds to programmable button 2
 * `KeyDefines.KEY_CODE_P3` corresponds to programmable button 3

### Remove current mapping

```
// Remove mapping for button 1
keyMapper.removeMapping(KeyDefines.KEY_CODE_P1);
```

### Map a key

```
keyMapper.mapKey(KeyDefines.KEY_CODE_P1, KeyDefines.KEY_0 /*or whatever you want*/ );
```

 - For barcode scan

```
// BUTTON_MODE is for barcode scan
keyMapper.mapKey(KeyDefines.KEY_CODE_P1, KeyDefines.BUTTON_MODE);
```




