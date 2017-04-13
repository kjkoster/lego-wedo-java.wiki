This page documents how to control your LEGO contraptions using a USB LEGO WeDo Hub.

# TL;DR

1. Hook up your LEGO WeDo USB Hub to the USB port of your machine. Plug a motor into port A on your hub.
2. Add to pom.xml:

```xml
<dependency>
    <groupId>org.kjkoster</groupId>
    <artifactId>lego-wedo-java</artifactId>
    <version>2.2</version>
</dependency>
```
3. Use this code to get started. It runs the motor on port A for 5 seconds.

```java
import static java.util.concurrent.TimeUnit.SECONDS;
import org.kjkoster.wedo.systems.wedo.WeDoBricks;

public class WeDoUsbExample {
    public static void main(final String[] args) throws InterruptedException {
        final WeDoBricks weDoBricks = new WeDoBricks();

        weDoBricks.motorA((byte) 0xff);
        Thread.sleep(SECONDS.toMillis(5L));
        weDoBricks.motorA((byte) 0x00);
    }
}
```

# Hardware
[LEGO WeDo](https://education.lego.com/en-us/products/lego-education-wedo-construction-set/9580) is a great way to get young kids interested in robotics.

## WeDo USB HUB Permissions Under Linux
By default, the WeDo hubs get permissions that allow only root to write to the device. Here is the typical warning that you get in this situation.

```shell
$ ./wedo list
unable to read product name from 0006:0004:00, permission issue?
No LEGO WeDo hubs found.
```

To grant non-root users to access the WeDo devices, create a file named /etc/udev/rules.d/wedo.rules with the following incantation:

```
ATTRS{idVendor}=="0694", ATTRS{idProduct}=="0003", SUBSYSTEMS=="usb", ACTION=="add", MODE="0666"
```

Then unplug the WeDO hubs and plug them back in. Your LEGO WeDo hubs should now be accessible.

# Testing on Command Line
Lego-wedo-java comes with a command line utility that you may use to get started without coding. The utility was designed to be used for quick experiments. You will find it is very limited in what features of WeDo it exposes.

# Maven POM

# Java Code

# Working Example