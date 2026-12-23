# Programs for the Duckiebot (Experiments 3 and 4)

These programs run on the robot.
Setup of the robot: [initial setup](../../doc/lecture_Nordling2026_Exp3And4/manual-initial-setup.md).

## The schedule file: what you edit

`schedule_<ROBOT>.json` holds every number that belongs to **your** robot.
`straight_line_pi.py` reads it, so you change the robot's behaviour by editing this file and never the Python code.
It is used for Task 3 and the bonus only; Tasks 1 and 2 take their settings from the command line.

Start from the example and replace every number with your own:

```bash
cp schedule_R6_example.json schedule_<ROBOT>.json
```

| Field | What it tells the controller |
|---|---|
| `robot` | Robot name, such as `R6`. |
| `wall_side` | `L` or `R`: the side of the sensor and the wall. It sets which way the robot must steer. |
| `d_ref_m` | Distance to keep from the wall, in m (0.30). |
| `dt` | Sample time in s (0.06, one sensor ping). |
| `stop_time` | Seconds at duty 0 before the robot reverses. |
| `dead_zone` | Duty at which each wheel starts to turn, forward and backward, from Experiment 2. |
| `rows` | One entry per speed, see below. |
| `sim` | Model of the robot, used only with `--simulate`. |

### Rows

`F1` to `F3` are forward speeds, `B1` to `B3` backward speeds.
Task 3 needs only `F1`; the bonus needs all six.

| Field of a row | Meaning |
|---|---|
| `name` | The name you give in `--sequence`, such as `F1`. |
| `speed` | Mean wheel speed in rad/s, negative backward. |
| `duty_left`, `duty_right` | Feedforward duties: what drives the robot nearly straight without feedback (for `F1`, your Task 2 result). |
| `kp`, `ki`, `kd` | PID gains, in duty per metre of error, from your own design. |

### What happens with these numbers

Every `dt` seconds the program:

1. measures the distance `d` to the wall (median of the last 3 pings);
2. computes the error `d - d_ref_m`;
3. computes a correction from the error with `kp`, `ki` and `kd`;
4. adds half of the correction to one wheel's feedforward duty and subtracts half from the other, so that the robot steers back;
5. limits the correction, so that no wheel drops into its dead zone or exceeds full duty.

`--sequence F1:8 0:1 B1:8` drives row `F1` for 8 s, stands for 1 s, then drives row `B1` for 8 s.

## The scripts

### `hcsr04_test.py`: is the sensor working?

Tests the ultrasonic sensor before you drive.
`wiring` finds wiring faults, `repeat` measures the noise; other tests cover range, sample rate, targets and beam width.

```bash
python3 hcsr04_test.py wiring
```

### `wall_experiment.py`: Tasks 1 and 2, no feedback

Drives beside the wall and logs the distance.
`fixed` puts the same duty on both wheels (Task 1), so you see the drift.
`manual` lets you trim one wheel with `+`, `-`, `]` and `[` (Task 2).

```bash
python3 wall_experiment.py fixed --robot <ROBOT> --wall-side <L|R> --duties 0.6
```

### `straight_line_pi.py`: Task 3 and the bonus, with feedback

Runs the PID controller with the numbers of your schedule file.
Try it first with `--simulate`, which moves no motor.

```bash
python3 straight_line_pi.py --schedule schedule_<ROBOT>.json --sequence F1:8 --simulate
```

It also needs the package `duckiebot_analysis` from `src/`, copied into the same folder on the robot.

## Stopping the robot

`q`, space or Ctrl+C stops the motors.
A run also stops by itself when the robot gets too close to or too far from the wall, or loses the echo.

The full commands for each task are in the [Experiment 3](../../doc/lecture_Nordling2026_Exp3And4/protocol-experiment3.md) and [Experiment 4](../../doc/lecture_Nordling2026_Exp3And4/protocol-experiment4.md) protocols.
