1. Tap using W3C Actions
Example: Tap at screen coordinates (500, 800).

```
import org.openqa.selenium.interactions.PointerInput;
import org.openqa.selenium.interactions.Sequence;
import org.openqa.selenium.interactions.Pause;
import org.openqa.selenium.interactions.PointerInput.Origin;

import java.time.Duration;
import java.util.Collections;

public void tap(int x, int y) {

    PointerInput finger = new PointerInput(
        PointerInput.Kind.TOUCH, "finger"
    );

    Sequence tap = new Sequence(finger, 1);

    tap.addAction(finger.createPointerMove(
        Duration.ZERO, Origin.viewport(), x, y));

    tap.addAction(finger.createPointerDown(
        PointerInput.MouseButton.LEFT.asArg()));

    tap.addAction(finger.createPointerUp(
        PointerInput.MouseButton.LEFT.asArg()));

    driver.perform(Collections.singletonList(tap));
}
```
2. Common touch gestures </br>
Swipe
```
PointerInput finger =
    new PointerInput(PointerInput.Kind.TOUCH, "finger");

Sequence swipe = new Sequence(finger, 1);

swipe.addAction(finger.createPointerMove(
    Duration.ZERO, PointerInput.Origin.viewport(), 500, 1200));

swipe.addAction(finger.createPointerDown(
    PointerInput.MouseButton.LEFT.asArg()));

swipe.addAction(new Pause(finger, Duration.ofMillis(200)));

swipe.addAction(finger.createPointerMove(
    Duration.ofMillis(600),
    PointerInput.Origin.viewport(), 500, 400));

swipe.addAction(finger.createPointerUp(
    PointerInput.MouseButton.LEFT.asArg()));

driver.perform(Collections.singletonList(swipe));
```
Long press
```
Sequence longPress = new Sequence(finger, 1);

longPress.addAction(finger.createPointerMove(
    Duration.ZERO, PointerInput.Origin.viewport(), 500, 800));

longPress.addAction(finger.createPointerDown(
    PointerInput.MouseButton.LEFT.asArg()));

longPress.addAction(new Pause(finger, Duration.ofMillis(2000)));

longPress.addAction(finger.createPointerUp(
    PointerInput.MouseButton.LEFT.asArg()));

driver.perform(Collections.singletonList(longPress));
```

Double tap
```
Sequence doubleTap = new Sequence(finger, 1);

doubleTap.addAction(finger.createPointerMove(
    Duration.ZERO, PointerInput.Origin.viewport(), 500, 800));

doubleTap.addAction(finger.createPointerDown(
    PointerInput.MouseButton.LEFT.asArg()));

doubleTap.addAction(finger.createPointerUp(
    PointerInput.MouseButton.LEFT.asArg()));

doubleTap.addAction(new Pause(finger, Duration.ofMillis(100)));

doubleTap.addAction(finger.createPointerDown(
    PointerInput.MouseButton.LEFT.asArg()));

doubleTap.addAction(finger.createPointerUp(
    PointerInput.MouseButton.LEFT.asArg()));

driver.perform(Collections.singletonList(doubleTap));
```
