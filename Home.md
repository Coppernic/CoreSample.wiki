Welcome to the CoreSample wiki!
===============================

This wiki aims to provide quit start in using CpcCore lib from [Coppernic](https://www.coppernic.fr/)

More documentation are available [here](https://coppernic.github.io/)

Build
-----

**build.gradle**

```groovy
repositories {
        //[...]
        maven { url "https://artifactory.coppernic.fr/artifactory/libs-release" }
    }
```

```groovy
dependencies {
    implementation(group: 'fr.coppernic.sdk.cpcutils', name: 'CpcUtilsLib', version: '6.17.0', ext: 'aar')
    implementation(group: 'fr.coppernic.sdk.core', name: 'CpcCore', version: '1.6.1', ext: 'aar') {
        transitive = true
    }
}
```

 * Last versions of libs can be found in [artifactory](https://artifactory.coppernic.fr/artifactory/webapp/#/home)
 * `implementation` is a key work of android gradle plugin 3.x.x, if you are using a older plugin, consider using `compile` instead

Hdk
---

How to use hdk on : 

 * [C-One](cone)
 * [C-izi](cizi)

Power
-----

 - [power package](power) <- **new**
 - [powermgmt package](powermgmt) <- **legacy**

Others
--------

 * [Settings](settings)
 * [Key Mapping](mapping)

