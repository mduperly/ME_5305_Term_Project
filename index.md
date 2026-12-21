---
layout: default
title: Ping Pong Turret
---

<p class="eyebrow" id="overview">ME 5305 Mechatronics III · Cal Poly · Fall 2026</p>

# Ping Pong Turret

<p class="lede">A three-wheel ping pong ball launcher on a yawing turret, run by a custom STM32 controller board we designed, had assembled, debugged and brought up ourselves. A Pittman gearmotor aims the turret, three brushless flywheels launch the ball, and a servo-driven piston feeds one ball per shot.</p>

<p class="authors">Michael Duperly and Eric Lee</p>

<div class="btn-row">
  <a class="btn primary" href="https://github.com/mduperly/ME_5305_Term_Project">Project repository on GitHub ↗</a>
  <a class="btn" href="#videos">Demonstration videos</a>
  <a class="btn" href="{{ '/hardware/rev1f/Schematic_Rev_1F.pdf' | relative_url }}">Rev 1F schematic (PDF)</a>
</div>

<figure>
  <video controls preload="metadata" poster="{{ '/assets/video/demo-full.jpg' | relative_url }}">
    <source src="{{ '/assets/video/demo-full.mp4' | relative_url }}" type="video/mp4">
  </video>
  <figcaption><b>Final demonstration, auto mode.</b> One press of the fire button homes the turret. It then parks at center, spins the three flywheels up one at a time and starts sweeping. Every later press feeds and launches one ball.</figcaption>
</figure>

<div class="facts">
  <div class="fact"><b>STM32F411</b><span>Cortex-M4 at 96 MHz</span></div>
  <div class="fact"><b>Rev 1F PCB</b><span>4 layers, assembled by JLCPCB</span></div>
  <div class="fact"><b>3 flywheels</b><span>RS2205 BLDC motors, BLHeli ESCs</span></div>
  <div class="fact"><b>C++ firmware</b><span>Non-blocking state machines on the STM32 HAL</span></div>
</div>

**What we demonstrated:** the full auto sequence on our own board: two-touch homing, centering, a staggered flywheel spin-up, a yaw sweep between three aim points, one ball launched per button press, and an E-stop that cuts motor power at any point and recovers by re-homing. The [results section](#results) covers what we didn't get to.

## Problem and system design {#system-design}

### The problem

A ball launcher on a turret has to do three things at once without getting in each other's way: point in a commanded direction, keep three flywheels at a steady speed, and push exactly one ball into those wheels when asked. All of it runs from a single 12 V, 5 A wall supply. That supply limit turned out to drive a surprising number of our design decisions, because three brushless motors accelerating together can ask for far more current than it can deliver.

We also wanted the operator to be able to stop everything instantly, so nothing in the firmware is allowed to block, and the E-stop cuts motor power in hardware rather than relying on code.

<div class="grid-2">
  <figure><img src="{{ '/assets/img/robot-assembled.jpg' | relative_url }}" alt="The assembled turret on the bench"><figcaption><b>The finished turret.</b> Flywheel head on top of the yaw stage, ball tube on the right, controller board and wiring on the base.</figcaption></figure>
  <figure><img src="{{ '/assets/img/cad-turret-iso.png' | relative_url }}" alt="CAD model of the turret"><figcaption><b>CAD model.</b> The servo and crank sit under the platform and push balls up the tube into the flywheels. The two-bar linkage on the right turns the turret.</figcaption></figure>
</div>

### How the pieces fit together

<figure class="diagram">
  <img src="{{ '/assets/diagrams/block_diagram.svg' | relative_url }}" alt="System block diagram">
  <figcaption><b>Figure 1. System block diagram, as demonstrated.</b> Solid lines carry power or drive signals; dashed lines are sensor and operator inputs. The AS5047P flywheel encoders are fitted and wired but not used by the final firmware.</figcaption>
</figure>

| Subsystem | Hardware | Driven by | Firmware |
| --- | --- | --- | --- |
| Launcher | 3 × RS2205 2300 KV BLDC motors, 3 × BLHeli ESCs | TIM3 CH1–3, 50 Hz, 1100–2000 µs | `BLDCMotor`, `Launch` |
| Yaw axis | Pittman PG6712A077-R3, 16:1 gearbox, DRV8871 H-bridge | TIM4 CH3/CH4, 20 kHz PWM | `yawmotor`, `YawAim` |
| Yaw position | 256 CPR motor encoder (8192 counts per output revolution) | TIM2 in encoder mode | `Encoder` |
| Homing | Limit switch A, active low, on an interrupt line | PA2 (EXTI) | `LimitSwitch`, `YawHoming` |
| Ball feed | SG90 servo driving a crank and piston | TIM1 CH1, 50 Hz | `Servo`, `Launch` |
| Ball sensor | SEN05003 IR break beam | PA5 | `BallBeam` |
| Operator | Fire button, E-stop, UART terminal | PA0, PA1 (EXTI), USART1 | `main.cpp` |

The mechanical, electrical and firmware sides meet in a few specific places. The flywheels only see a throttle command, so the ESCs handle commutation and the firmware's job is to change that command gently. The yaw stage is a geared DC motor with an encoder, which lets the board home against a switch and then hold any angle in software. The feed is a timed servo move, which keeps it independent of the sensor problems described in the [results](#results).

### Auto-mode operating sequence

<figure class="diagram">
  <img src="{{ '/assets/diagrams/auto_sequence.svg' | relative_url }}" alt="Auto-mode operating sequence">
  <figcaption><b>Figure 2. What the demo runs.</b> The fire button is the only input in auto mode: the first press homes, every press after that fires.</figcaption>
</figure>

1. Power on. All outputs start in a safe state and the ESCs see their 1000 µs idle pulse.
2. The first press of the fire button starts homing: two touches on limit switch A, then a move to center.
3. The turret holds center for 5 s while the ESCs arm and the flywheels spin up one at a time.
4. It then sweeps right 40°, back to center, left 50° and back, holding 2 s at each stop.
5. Each press of the fire button feeds and launches one ball. Balls are loaded into the tube by hand.
6. The E-stop cuts motor power at any time. Releasing it and pressing fire re-homes, since the turret may have been moved by hand.

A keyboard mode over UART (115200 baud) exposes each step on its own for testing: `a` arm, `f` spin up, space fire, `l`/`r` aim, `h` home, `n`/`t`/`b`/`j`/`k` spin presets, `x` stop, `m` toggle mode.

## Mechanical design {#mechanical}

The turret has three parts: a base that holds the board, the feed and the yaw motor; a rotating stage; and the flywheel head.

- **Flywheel head.** Three RS2205 motors sit 120° apart around the end of the barrel, so the ball is pinched by all three wheels. Each wheel is a two-piece design: a rigid printed hub and rim with a soft TPU tire, so the tire grips the ball while the hub stays true at speed. Running the three wheels at different speeds gives topspin, backspin or side spin.
- **Yaw drive.** The Pittman gearmotor turns the stage through a two-bar linkage. This was the least successful part of the mechanical design (see [limitations](#results)).
- **Feed.** An SG90 servo drives a crank and piston at the bottom of a vertical tube. Balls wait in the tube, and one stroke pushes the bottom ball up into the wheels.

<div class="grid-3">
  <figure><img src="{{ '/assets/img/cad-front.png' | relative_url }}" alt="Full robot CAD, view 1"></figure>
  <figure><img src="{{ '/assets/img/cad-view-2.png' | relative_url }}" alt="Full robot CAD, view 2"></figure>
  <figure><img src="{{ '/assets/img/cad-view-3.png' | relative_url }}" alt="Full robot CAD, view 3"></figure>
</div>
<figcaption>Three views of the full robot in Fusion: base and feed column, yaw stage and linkage, and the flywheel head. The CAD files will be added to <code>hardware/cad/</code> in the repository.</figcaption>

## Electronics and PCB {#electronics}

We designed a single controller board, Rev 1F, in Fusion Electronics. It is a 4-layer board with all parts on the top side, fabricated and fully assembled by JLCPCB, so the only soldering we did ourselves was rework.

<div class="grid-2">
  <figure><img src="{{ '/assets/img/pcb-3d-iso.png' | relative_url }}" alt="3D render of the Rev 1F board"><figcaption><b>Rev 1F, 3D render.</b></figcaption></figure>
  <figure><img src="{{ '/assets/img/pcb-assembled-top.jpg' | relative_url }}" alt="Assembled Rev 1F board"><figcaption><b>Rev 1F as delivered by JLCPCB.</b></figcaption></figure>
</div>

### Power distribution

| Rail | Source | Feeds | Why |
| --- | --- | --- | --- |
| +12 V | Wall supply through J1 and Q1, a P-FET for reverse-polarity protection | Buck regulator, E-stop | A backwards barrel plug can't damage anything |
| VMOT | +12 V through the E-stop, in series | ESCs (screw terminal), DRV8871 | Pressing the E-stop removes motor power in hardware, whatever the firmware is doing |
| +5 V | LM2576 buck regulator | Servo, sensors, 3.3 V regulator | A switcher keeps heat low when stepping 12 V down |
| +3.3 V | LDO from +5 V | MCU, logic | Quiet supply and ADC reference |

The firmware also reads the E-stop (PA1) and a ÷6 divider on VIN (PA4), so it knows when motor power is gone and can watch for supply sag.

Removable jumpers (JP1 and JP2) between each regulator and its rail let us bring the board up one stage at a time and measure each rail before anything downstream was powered ([validation](#validation)).

### Key part choices

- **STM32F411CEU6.** Enough timers for every PWM and encoder channel without sharing (TIM1–TIM4), at 96 MHz. Figure 3 shows the final pin assignment.
- **DRV8871 for the yaw motor.** A single-chip H-bridge with built-in current limiting (set to about 2.1 A by a resistor). It needs only two PWM inputs, so the yaw drive is two timer channels.
- **Off-the-shelf ESCs for the flywheels.** Driving three brushless motors from our own board would have meant three more power stages. Commercial ESCs take a standard 50 Hz servo-style pulse, so the board only provides three timer outputs.
- **Connectors keyed by function.** Separate headers for each ESC, the servo, the encoders, the limit switches and the break beam, labeled on the silkscreen, so the robot could be wired and rewired without the schematic in hand.

<figure>
  <img src="{{ '/assets/img/cubemx-pinout.png' | relative_url }}" alt="STM32CubeMX pinout">
  <figcaption><b>Figure 3. Final STM32CubeMX pin assignment.</b> Every function has its own timer or EXTI line, so no two subsystems share a peripheral.</figcaption>
</figure>

<div class="grid-2">
  <figure><img src="{{ '/assets/img/pcb-layout-top.png' | relative_url }}" alt="Top copper layer"><figcaption><b>Top layer with pours.</b> Signal routing on the outer layers, GND and +3.3 V planes inside.</figcaption></figure>
  <figure><img src="{{ '/assets/img/pcb-fab-top.png' | relative_url }}" alt="JLCPCB board preview"><figcaption><b>JLCPCB's production preview</b> of the top side.</figcaption></figure>
</div>

The full schematic is in the repository: [hardware/rev1f/Schematic_Rev_1F.pdf]({{ '/hardware/rev1f/Schematic_Rev_1F.pdf' | relative_url }}), along with the BOM, placement file, Gerbers and the Fusion design.

### The J1 short {#the-j1-short}

Both assembled boards arrived with VIN, GND and +3.3 V shorted together: 0.2 Ω between them, before any power had been applied. A bare spare board had the same short, so it wasn't an assembly defect.

Comparing our drill file with the production files JLCPCB used showed the cause. Our footprint for the barrel jack (J1) used round holes. JLC's CAM step added three plated slots at J1, and those slots cut about 0.23 mm into the inner GND plane (layer 2) and the +3.3 V plane (layer 3). The slot plating then connected those planes to the jack pins and to each other. Cutting the J1 corner off the spare board cleared the short, which confirmed it.

<div class="grid-2">
  <figure><img src="{{ '/assets/img/j1-jlc-slots.png' | relative_url }}" alt="JLC production slots on the inner layers"><figcaption><b>From JLC's production files.</b> Grey: the slots JLC added. Red: plane copper of another net inside each slot.</figcaption></figure>
  <figure><img src="{{ '/assets/img/j1-spare-corner-cut.jpg' | relative_url }}" alt="Spare board with the J1 corner cut off"><figcaption><b>The test that confirmed it:</b> with the J1 corner cut off, the spare board's short was gone.</figcaption></figure>
</div>

**The repair (board A).** We removed the jack, milled out all three slots, sealed the exposed plane edges with superglue, hot-glued the jack back in place and soldered its tabs to the top VIN copper and bottom GND copper. Power still enters through J1, so the reverse-polarity FET still protects the board. +3.3 V to GND went from 0.2 Ω to 425 kΩ, and the staged power-up in the next section passed.

<div class="grid-2">
  <figure class="tall"><img src="{{ '/assets/img/j1-milling.jpg' | relative_url }}" alt="Milling out the J1 slots"><figcaption><b>Milling out the slots.</b></figcaption></figure>
  <figure class="tall"><img src="{{ '/assets/img/j1-after-milling.jpg' | relative_url }}" alt="Board A after milling"><figcaption><b>Board A after milling.</b></figcaption></figure>
</div>

<div class="callout"><p><b>What we'd change:</b> define the jack's slots in our own footprint, with clearance in every plane, and review the fab's production files before releasing the order. The issue was neither purely our footprint nor purely the fab's CAM step, but the combination.</p></div>

## Firmware {#firmware}

The firmware is C++ on the STM32 HAL, built in STM32CubeIDE. Everything runs in one cooperative main loop. Each subsystem is a class with an `update()` method that checks the time with `HAL_GetTick()`, does at most one small step and returns. Interrupts only set flags or latch a value: the fire button sets a flag, the E-stop forces the outputs safe, and limit switch A captures the encoder angle at the instant it closes.

The payoff is that the E-stop check, the UART console and every subsystem get serviced every pass of the loop, and nothing ever waits on anything else.

```cpp
while (1) {
    if (estop_pressed()) estop_flag = true;
    if (estop_flag) { safe_outputs(); /* wait for release + fire */ continue; }

    // ... handle the fire button (auto mode) or a key (keyboard mode) ...

    homing.update();
    if (homing.done() && !aim.enabled()) sweep_start();
    sweep_update();
    aim.update();
    launch.update();
}
```

### Code structure

| File | Class | What it does |
| --- | --- | --- |
| `main.cpp` | — | Peripheral setup, main loop, auto sweep, keyboard commands, interrupt callbacks |
| `BLDCMotor.h/.cpp` | `BLDCMotor` | One ESC channel: throttle % to pulse width |
| `launch.h/.cpp` | `Launch` | Launcher state machine: arming, staggered spin-up, spin presets, feed timing |
| `yawmotor.h/.cpp` | `yawmotor` | DRV8871 driver: signed duty cycle to two PWM channels |
| `encoder.h/.cpp` | `Encoder` | TIM2 encoder count to output-shaft angle |
| `yaw_homing.h/.cpp` | `YawHoming` | Two-touch homing state machine |
| `yaw_aim.h/.cpp` | `YawAim` | Proportional position control of the yaw stage |
| `limit_switch.h/.cpp` | `LimitSwitch` | Limit switch input, latched by its interrupt |
| `Servo.h/.cpp` | `Servo` | Angle to a 50 Hz servo pulse |
| `BallBeam.h/.cpp` | `BallBeam` | IR break-beam input |
| `MagEncoder.h/.cpp` | `FlywheelEncoder` | AS5047P speed measurement over SPI (written, not used in the demo) |

### Clock and timer plan

The board runs from an 8 MHz crystal. The PLL brings it to a 96 MHz system clock, and every timer below runs at 96 MHz.

| Timer | Prescaler | Period | Result | Why |
| --- | --- | --- | --- | --- |
| TIM3 (ESCs) | 95 | 19 999 | 1 µs tick, 50 Hz | The compare value *is* the pulse width in µs |
| TIM1 (servo) | 95 | 19 999 | 1 µs tick, 50 Hz | Same standard RC-servo frame |
| TIM4 (yaw) | 0 | 4 799 | 20 kHz | Above hearing, with 4800 duty steps |
| TIM2 (yaw encoder) | 0 | 2³² − 1 | 32-bit counter | Never wraps during a session |

The 1 µs tick keeps the ESC driver to a couple of lines. Zero percent sends the 1000 µs idle pulse the ESCs arm on, and 1–100 % maps onto the 1100–2000 µs range we programmed into all three ESCs:

```cpp
if (percent == 0) { setPulseWidth(_idlePulse); return; }        // 1000 us: stopped, ESC can arm
uint16_t pulse = _minPulse + ((uint32_t)percent * (_maxPulse - _minPulse)) / 100;
__HAL_TIM_SET_COMPARE(_htim, _channel, pulse);                  // TIM3 ticks are 1 us
```

### Launcher: protecting the supply

Early in testing we stepped all three flywheels to 30 % at once on the 12 V, 5 A supply. All three stopped abruptly, and one ESC never drove its motor again. A brushless motor at rest has no back-EMF, so a throttle step draws a large current spike, and three at once is far beyond what a 5 A brick can supply. It also pushes energy back onto the rail when the wheels brake.

That failure shaped the final launcher:

- **Staggered, ramped spin-up.** `Launch` ramps one wheel at a time, 1 % every 100 ms, and waits 1 s after each wheel reaches its goal before starting the next.
- **ESCs configured, not guessed.** We set all three ESCs in BLHeliSuite to the same 1100–2000 µs range, turned brake-on-stop off, and turned off throttle calibration by signal, so a brownout can't silently change the range.
- **Limits on every wheel.** Each wheel's goal is clamped between 12 % (the lowest throttle all three start reliably at) and 60 %.

```cpp
int i = 0;
while (i < 3 && out_[i] == wheelGoal(i)) i++;        // first wheel not at its goal yet
if (i < 3) {
    // step out_[i] by at most RAMP_STEP toward its goal ...
    motor_[i]->setThrottle(out_[i]);
    if (out_[i] == goal) next_wheel_t_ = now + WHEEL_GAP_MS;   // pause before the next wheel
}
```

<figure class="diagram">
  <img src="{{ '/assets/diagrams/launch_fsm.svg' | relative_url }}" alt="Launch state machine">
  <figcaption><b>Figure 4. <code>Launch</code> state machine.</b> <code>fire()</code> is only accepted in READY, so a ball can't be fed into stopped or still-accelerating wheels. Changing the spin preset sends it back through the ramp.</figcaption>
</figure>

Spin comes from running the wheels at different speeds: a preset adds an offset to one or two wheels, and that offset goes through the same ramp.

### Yaw homing: two touches

<figure class="diagram">
  <img src="{{ '/assets/diagrams/homing_fsm.svg' | relative_url }}" alt="Yaw homing state machine">
  <figcaption><b>Figure 5. <code>YawHoming</code> state machine.</b> Every moving state has a timeout, so a stuck axis faults instead of driving forever.</figcaption>
</figure>

A single fast touch on a limit switch gives a position that depends on how fast the stage arrived. `YawHoming` touches the switch twice. The limit-switch interrupt stops the motor and latches the encoder angle at the moment of contact. If the two touches disagree by more than 10°, homing faults rather than trusting the result. Otherwise it sets the encoder to +45° (the switch position) plus however far the stage coasted after the interrupt, so the reference is the switch and not wherever the stage happened to stop:

```cpp
float coast = enc_.getAngle() - second_hit_;
enc_.setAngle(HOME_ANGLE_DEG + coast);
```

### Yaw aiming

`YawAim` is a proportional controller on the encoder angle with a small deadband. The yaw stage needs a large duty cycle just to move, and more when turning left than right because of the linkage, so the controller applies a direction-dependent minimum duty:

```cpp
float duty = ENC_SIGN * KP * error;          // + = toward LIM_A, - = left
float min_duty = (duty > 0) ? MIN_FWD         // 70 % toward the switch
               : MIN_LEFT_START + frac * (MIN_LEFT_END - MIN_LEFT_START);  // 85 → 95 % going left
```

### Safety and test builds

- **E-stop.** Hardware cuts VMOT. The firmware sees PA1 drop on an interrupt, writes idle pulses to every ESC and zero duty to the yaw bridge, and holds there until the E-stop is released and fire is pressed. It then re-homes.
- **Timeouts** on every motion: homing, centering, spin-up and recovery.
- **Bench-test builds during development.** We used temporary builds that ran one subsystem at boot instead of the turret: a one-motor-at-a-time ESC test with a throttle cap that printed VIN and the lowest VIN seen, and a no-yaw mode that ran the launcher with the yaw disconnected. They let us test each subsystem on its own before running the whole system, and were removed from the final firmware.

## Validation {#validation}

### Board bring-up (Lab 10, board A after the J1 repair)

We powered the board from a bench supply at 12.0 V with a 100 mA current limit, adding one stage at a time with the regulator jumpers.

| Stage | Measurement | Expected | Measured |
| --- | --- | --- | --- |
| A: regulators isolated | Supply current | 5–10 mA | 6 mA |
| A | +12 V (TP1) | 11.9–12.1 V | 12.00 V |
| A | +5 V regulator output | 4.80–5.20 V | 5.067 V |
| B: +5 V connected | +5 V rail (TP2) | 4.80–5.20 V | 5.059 V |
| B | +3.3 V regulator output | 3.23–3.37 V | 3.296 V |
| C: all rails, blank MCU | Supply current | 15–25 mA | 11 mA |
| C | +3.3 V rail (TP3) | 3.23–3.37 V | 3.296 V |
| C | NRST, then with S1 pressed | ~3.3 V / 0 V | 3.293 V / 0 V |
| C | BOOT0 | 0 V | 0 V |
| C | VIN sense (PA4) | 2.00 V | 1.998 V |

This established that the repaired power path was sound before we connected the MCU's programming header or any motor. The VIN-sense reading also confirmed the ÷6 divider the firmware uses to estimate supply voltage.

### Subsystem and integration tests

| Test | Conditions | Expected | Observed | What it shows |
| --- | --- | --- | --- | --- |
| Firmware runs on the board | ST-LINK over SWD, UART at 115200 | Boot banner and key echo | Both correct | Clock tree and UART config are right on real hardware |
| ESC throttle range | ESC bench-test build, one motor at a time | Each motor starts at a low, similar throttle | The two Readytosky ESCs start smoothly and track each other; the replacement Multistar starts reliably but runs faster at the same throttle | A matched range is needed for consistent wheels, and ESC firmware differences still show through |
| Supply sag, one motor | ESC bench-test build, one motor at 18 % | VIN stays near 12 V | Lowest VIN 12.27 V | A single motor is well within the supply; the problem is three accelerating together |
| Limit switch, break beam | GPIO reads in the terminal | Active low | Both read 0 when pressed or blocked | Polarity constants in `main.h` are correct |
| Yaw encoder scale | One full output revolution, count read in the terminal | 8192 counts | 8192 counts | Angles are true output-shaft degrees |
| Homing | Repeated auto starts | Two touches within 10° | Homed and centered reliably during the demo | Two-touch homing with coast correction works |
| Full auto sequence | Final demonstration | Home, center, staggered spin-up, sweep, one shot per press | All steps worked in front of the class | End-to-end function on our own board |

## Demonstration videos {#videos}

<div class="video-card">
  <h3>Video 1. Fire button: homing and staggered spin-up</h3>
  <figure><video controls preload="metadata" poster="{{ '/assets/video/auto-home-spinup.jpg' | relative_url }}"><source src="{{ '/assets/video/auto-home-spinup.mp4' | relative_url }}" type="video/mp4"></video></figure>
  <p class="watch"><b>Watch for:</b> the fast first touch on the limit switch, the back-off and the slower second touch, then the move to center. After that, the flywheels start one at a time instead of together. That staggered start is what keeps the 5 A supply from collapsing.</p>
</div>

<div class="video-card">
  <h3>Video 2. Final demonstration, top-down view</h3>
  <figure><video controls preload="metadata" poster="{{ '/assets/video/demo-top-down.jpg' | relative_url }}"><source src="{{ '/assets/video/demo-top-down.mp4' | relative_url }}" type="video/mp4"></video></figure>
  <p class="watch"><b>Watch for:</b> the yaw sweep between its stops while the wheels hold speed, and a ball leaving the launcher on each press of the fire button.</p>
</div>

<div class="video-card">
  <h3>Video 3. E-stop</h3>
  <figure><video controls preload="metadata" poster="{{ '/assets/video/estop.jpg' | relative_url }}"><source src="{{ '/assets/video/estop.mp4' | relative_url }}" type="video/mp4"></video></figure>
  <p class="watch"><b>Watch for:</b> every motor stopping as soon as the E-stop is pressed, in the middle of operation.</p>
</div>

<div class="video-card">
  <h3>Video 4. Flywheel and launch testing</h3>
  <div class="vids-2">
    <video controls preload="metadata" poster="{{ '/assets/video/flywheel-test-1.jpg' | relative_url }}"><source src="{{ '/assets/video/flywheel-test-1.mp4' | relative_url }}" type="video/mp4"></video>
    <video controls preload="metadata" poster="{{ '/assets/video/flywheel-test-2.jpg' | relative_url }}"><source src="{{ '/assets/video/flywheel-test-2.mp4' | relative_url }}" type="video/mp4"></video>
  </div>
  <p class="watch"><b>Watch for:</b> launch tests from the day before the demo, with the feed and flywheels running together.</p>
</div>

## Results, limitations and hindsight {#results}

### What worked

- The full auto sequence on our own board: home, center, staggered spin-up, sweep, and one ball per press of the fire button.
- Two-touch homing with coast correction, timeouts and a repeatability check.
- A staggered, ramped flywheel spin-up that keeps the 5 A supply stable.
- An E-stop that cuts motor power in hardware and recovers by re-homing.
- A board that came back from a fabrication short through diagnosis and rework.

### Limitations that remained

- **Flywheel speed feedback isn't used.** The AS5047P encoders are mounted and the driver is written, but we ran out of time to configure SPI and close the loop, so READY is based on a timed settle instead of measured speed.
- **The wheel speeds aren't matched.** After losing one ESC we replaced it with a different model (a Multistar on older BLHeli firmware), which runs faster than the other two at the same throttle.
- **Spin presets were only tried in keyboard mode.** We never characterized how the ball's path changes with each preset.
- **The break beam can't count shots.** It sits where a waiting ball rests, so it reads blocked nearly all the time. We switched the feed to a timed servo push instead.
- **The SG90 is marginal for the feed crank.** Near both ends of its travel the crank and connecting rod line up, and the servo struggles. A full stroke sometimes needed help.
- **The yaw stage needs 70–95 % duty to move at all.** That leaves a narrow control range, so the turret settles into the deadband instead of tracking smoothly. Aim angles are also gearbox-shaft angles, not turret angles, because the linkage is nonlinear and we didn't map it.
- **The flywheels cut out above roughly 50 % throttle** with all three running, which we attribute to the supply's current limit.
- **The board's USB port is unused.** We used the UART console instead.

### With hindsight

- **Power the launcher from a battery,** or at least add bulk capacitance at the ESCs. A 3S LiPo can supply and absorb the current spikes that a wall brick can't, which would remove the 50 % ceiling and most of the ESC risk.
- **Choose actuators from measured loads.** We'd measure the stage friction and feed force first, then pick a stronger servo (an MG90S or a small geared DC motor) and a yaw drive with a direct or belt connection instead of the linkage, so a simple PI controller works at moderate duty.
- **Move the break beam to the barrel exit,** so it can confirm each shot and tell when the next ball is ready.
- **Close the flywheel speed loop** with the encoders that are already on the robot.

## Files and links {#files}

| What | Where |
| --- | --- |
| Firmware (STM32CubeIDE project) | [`Term_Project/`](https://github.com/mduperly/ME_5305_Term_Project/tree/main/Term_Project) |
| CubeMX configuration | [`Term_Project/Term_Project.ioc`](https://github.com/mduperly/ME_5305_Term_Project/blob/main/Term_Project/Term_Project.ioc) |
| Rev 1F schematic | [`hardware/rev1f/Schematic_Rev_1F.pdf`]({{ '/hardware/rev1f/Schematic_Rev_1F.pdf' | relative_url }}) |
| Rev 1F fabrication files (Gerbers, BOM, placement) | [`hardware/rev1f/`](https://github.com/mduperly/ME_5305_Term_Project/tree/main/hardware/rev1f) |
| Rev 1F Fusion design | [`hardware/rev1f/Project_Rev_1F.f3z`](https://github.com/mduperly/ME_5305_Term_Project/blob/main/hardware/rev1f/Project_Rev_1F.f3z) |
| Build, flash and run instructions | [README](https://github.com/mduperly/ME_5305_Term_Project#readme) |

**Team.**

- **Michael Duperly** led the electrical side: the Rev 1F schematic and 4-layer layout, part selection, the JLCPCB order, board bring-up, the J1 short diagnosis and rework, and the ESC configuration. On the mechanical side he designed the flywheel head's motor mounts and the two-piece flywheels (rigid hub and rim with a TPU tire).
- **Eric Lee** led the firmware: the driver classes, the `Launch` and `YawHoming` state machines, yaw control, the auto sequence and the tuning that got the full system working for the demo. He also designed most of the robot's mechanical structure, including the base, yaw stage and linkage, and the ball feed.
