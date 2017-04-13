This page documents how to control your LEGO contraptions using a USB LEGO WeDo Hub.

# TL;DR

1. Hook up your LEGO WeDo USB Hub to the USB port of your machine.
2. Add to pom.xml:

```xml
<dependency>
    <groupId>org.kjkoster</groupId>
    <artifactId>lego-wedo-java</artifactId>
    <version>2.1</version>
</dependency>
```
3. Use this code to get started. It runs the motor on port A for 5 seconds.

```java
import static java.util.concurrent.TimeUnit.SECONDS;

import org.kjkoster.wedo.systems.wedo.WeDoBricks;
import org.kjkoster.wedo.transport.usb.Usb;

public class WeDoUsbExample {
    public static void main(final String[] args) throws InterruptedException {
        final Usb usb = new Usb(false);
        final WeDoBricks weDoBricks = new WeDoBricks(usb, false);

        weDoBricks.motorA((byte) 0xff);
        Thread.sleep(SECONDS.toMillis(5L));
        weDoBricks.motorA((byte) 0x00);
    }
}
```

# Hardware

# Testing on Command Line

# Maven POM

# Java Code

# Working Example