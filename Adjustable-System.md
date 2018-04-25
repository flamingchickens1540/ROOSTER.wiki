# The Adjustable System

The Adjustable System is a fully self-contained telemetry and tuning system located in the `org.team1540.base.adjustables` package. It allows for easy placement of values (such as PID coefficients) on the SmartDashboard or Shuffleboard where they can be modified.

## Using Tunable Values

A _tunable_ value is a value where the SmartDashboard/Shuffleboard value takes precedence over what is set in robot code. Tunable values are changed from SmartDashboard/Shuffleboard, and as such should be used with things like PID coefficients. Tunables must be public `int`, `double`, `boolean`, or `String` fields.

To mark a value as tunable, add the `@Tunable` annotation and add the class to the `AdjustableManager`. The parameter passed to the annotation is the field's name on the SmartDashboard/Shuffleboard.

```java
public class Foo {
  @Tunable("A double")
  public double aDouble;
  @Tunable("An integer")
  public int anInt;
  @Tunable("A boolean")
  public boolean aBoolean;
  @Tunable("A string")
  public String aString;
  
  public Foo() {
    AdjustableManager.getInstance.add(this);
  }
}
```

The values in those variables will be kept updated with the latest values from the SmartDashboard/Shuffleboard.

Just because variable values are updated doesn't mean that they're updated at the places they're used. For example, when Talon SRX/Victor SPX PID coefficients are updated, they must be re-set. It's recommended to have a loop which constantly updates any values you are tuning. This can be done using a [`SimpleLoopCommand`](SimpleLoopCommand.md):

```java
public class PidSubsystem extends Subsystem {
  @Tunable("P")
  public double p;
  @Tunable("I")
  public double i;
  @Tunable("D")
  public double d;
  
  private ChickenTalon talon = new ChickenTalon(1);
  
  public PidSubsystem() {
    AdjustableManager.getInstance().add(this);
    
    // Create and start a loop command
    new SimpleLoopCommand("PidSubsystem update", () -> {
      talon.config_kP(p);
      talon.config_kI(i);
      talon.config_kD(d);
    }).start();
  }
}
```

However, this periodic updating sends a LOT of frames over the CAN bus and should **NOT** be used in competition code as it will overload the bus.

## Using Telemetry Values

A _telemetry_ value is a value where the value on the robot takes precedence over the value on the SmartDashboard/Shuffleboard and can be used to report the values of variables in robot code. Telemetry values are changed within robot code, and as such can be used to report things like algorithm variables. Telemetry values must be public `int`, `double`, `boolean`, `String`, or `Sendable` fields. `Sendable` is an interface implemented by most WPILib classes such as `PowerDistributionPanel` signifying that it can be placed on the SmartDashboard/Shuffleboard. To mark a field as a telemetry value, simply annotate it with `@Telemetry` and add the class to the AdjustableManager.

## Adding Classes to the AdjustableManager

For fields marked with `@Tunable` or `@Telemetry` in a class to be recognized, an instance of that class must be passed to the `AdjustableManager` using `AdjustableManager.getInstance().add()`. For static fields, any instance will do; for non-static fields, the specific instance of the class must be passed to the manager. If multiple instances of the same class are added to the `AdjustableManager`, due to labeling limitations, all tunable fields will contain the same values.

## Keeping Values Updated

The AdjustableManager updates variable values every time a new packet is received by the robot by piggybacking on WPILib's command-based framework. To keep everything running smoothly, you must call `Scheduler.getInstance().run()` in your main robot loop (`robotPeriodic()`). You'll be doing this already in big projects, but in smaller testing classes not using the command-based framework, it may not be already present.