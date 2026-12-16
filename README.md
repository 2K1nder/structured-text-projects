# Structured Text for PLCs

**IEC 61131-3 · Nine exercises · Simulation and code reading**

These short programs explore what happens during a PLC scan. Start with a single assignment, then follow a vehicle through a five-state sequence. Each file is a separate exercise. Several declare the same program name, `Main`.

## Follow the vehicle through one cycle

In [AGV_FLEET](AGV_FLEET), the controller evaluates one branch of a `CASE` statement per scan. With a clear path and no wall, the state after each successive scan is `1 → 2 → 4 → 0`.

```mermaid
flowchart LR
    I([0 · Idle]) -->|Path clear| M[1 · Moving]
    M -->|No wall| T[2 · Turning]
    T -->|Path clear| S[4 · Stopped]
    M -->|Wall detected| O[3 · Obstacle]
    O -->|Next scan| I
    S -->|Next scan| I
```

Try setting `wall_detected` while the vehicle is moving. The next state is **3**, then **0**. The diagram follows the assignments in the file. Some comments describe a different intended sequence. States 0 and 2 hold their value until the path clears.

## Exercise index

| Topic | Source file | What to observe |
| --- | --- | --- |
| Assignment | [Production counter](Production_count) | The initial value is 99. The program writes zero on every scan. |
| Data transfer | [Recipe transfer](Recipe_transfer) | The active setpoint takes the staged value of 42. |
| Arithmetic | [Batch charge](BATCH_CHARGE) | Three feeds total 201. Adding 10 leaves an odd total of 211 for two drums. Check how your runtime handles integer division. |
| Drive tags | [Conveyor VFD](CONVEYOR_VFD) | The example assigns speed, load and RPM as fixed dashboard values. |
| Boolean logic | [Guard interlock](GUARD_INTERLOCK) | Both inputs are assigned TRUE inside the example. Change the assignments in a simulation copy to test the other cases. |
| Permissives | [Interlock permissive](INTERLOCK_PERMISSIVE) | Trace three comparisons and the negated trip flag. |
| Conditional logic | [Signal head](SIGNAL_HEAD) | The current branch handles a timer value of 50. The remaining ranges are listed in comments. |
| Timers | [Indicator panel](Indicator%20Panel) | Draft with two one-second TON timers. The output update is unfinished. |
| State machine | [AGV fleet](AGV_FLEET) | Compare the normal route with the obstacle branch above. |

## Working with the examples

Open a file on GitHub to read it. For a simulation, copy one example into a fresh program in your IEC 61131-3 editor and check the declaration and statement syntax for that runtime. These are learning exercises, including partial drafts. They have no hardware validation or safety certification.

**Larger examples** · [Siemens SCL blocks](https://github.com/2K1nder/s7-1200-pumping-station/tree/main/plc/blocks) · [Modicon PLCopen exports](https://github.com/2K1nder/m241-modbus-pump-control/tree/main/plc) · [Lab reports](https://github.com/2K1nder/process-control-projects)

[MIT license](LICENSE)
