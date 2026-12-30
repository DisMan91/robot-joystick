<img src="logo.svg" width="96" alt="The Robot Joystick logo: a small robot with a joystick for an antenna">

# Robot Joystick

Drive LEGO, MATRIX and Nezha robots with a game controller, a joystick or the keyboard. It is one HTML file for Chrome or Edge, with nothing to install.

No robot at hand? Practice mode gives you a robot on the screen, with sensors, walls and a line to follow.

![Robot Joystick with a practice SPIKE Prime robot on the mat](screenshot.png)

## Features

- **15 robot kits**, over USB or Bluetooth
- **PlayStation, Xbox, Logitech and other controllers**, plus the keyboard. Every control can be changed.
- **Three driving styles:** one stick, two sticks, or car pedals
- **Motors and servos:** choose what each port does, reverse it, test it, and send servos back to their start
- **Live sensor readings** for every port of every kit
- **Motion sensor ball:** a horizon ball that shows how the robot leans and how far it has turned
- **Wall stop:** the robot brakes before it hits something
- **Line following** with your own P, I and D values
- **Wheel speed control** with PID, for robots that drift or slow down on slopes
- **Practice mode** with six ready lines, or a line you draw yourself
- **Your own stage:** put a picture of a competition mat, a drawing or a photo of your floor on the practice mat, at its real size. The sensors read the picture.
- **Tune for this line:** measures the line and its corners, tries about 2,000 PID and speed settings, and keeps the fastest one that stays on the line (practice mode only)
- **Your own robot on the screen**, from a photo that never leaves your browser

![A line after tuning. Green is fast, orange is slow.](tuning.png)

![The robot following a line on an uploaded stage](stage.png)

## Start

1. Download [`Robot Joystick.html`](Robot%20Joystick.html). On its GitHub page, press **Download raw file**.
2. Open it in Google Chrome or Microsoft Edge on a computer.
3. Pick your kit in the **Robot** list.
4. Press **Practise without a robot**, or connect your robot with the steps shown on the screen.
5. Drive with the arrow keys or W A S D. Press **Space** to stop.

To use a controller, plug it in and press any button on it.

All the details are in the [manual](Robot%20Joystick%20manual.docx).

## Supported kits

| Kit | USB | Bluetooth | Receiver program needed |
|---|:---:|:---:|:---:|
| LEGO MINDSTORMS EV3 | ✓ | ✓ | |
| LEGO MINDSTORMS NXT | | ✓ | |
| LEGO SPIKE Prime | | ✓ | |
| LEGO SPIKE Essential | | ✓ | |
| LEGO Robot Inventor, or SPIKE with older firmware | ✓ | ✓ | |
| LEGO BOOST | | ✓ | |
| LEGO Technic hub (Control+) | | ✓ | |
| LEGO City and train hub (Powered Up) | | ✓ | |
| LEGO WeDo 2.0 | | ✓ | |
| LEGO WeDo (first version) | ✓ | | |
| LEGO DUPLO train | | ✓ | |
| MATRIX Mini R4 | ✓ | ✓ | ✓ |
| MATRIX Mini (older, Arduino UNO R3) | ✓ | | ✓ |
| Nezha V2 / Nezha Pro | ✓ | | ✓ |
| Nezha (first version) | ✓ | | ✓ |

- **Receiver program:** MATRIX and Nezha need a small program on the board. Save it from inside Robot Joystick and put it on the board once. If you installed it before version 15, save it again to see how the robot leans. MATRIX Mini (older) does not need this.
- **Nezha without a cable:** use a second micro:bit, plugged into the computer.
- **SPIKE Prime:** a small helper program is copied to slot 19 on the hub. It replaces anything already in that slot.

## Standard controls

| Action | Keyboard | Xbox | PlayStation |
|---|---|---|---|
| Drive and turn | Arrow keys or W A S D | Left stick | Left stick |
| Extra motor 1 | E / Q | RB / LB | R1 / L1 |
| Extra motor 2 | R / F | D-pad up / down | D-pad up / down |
| Go slowly while held | C | X | Square |
| Horn | H | Y | Triangle |
| Reset servos | Z | A | Cross |
| Wall stop on/off | G | D-pad left | D-pad left |
| Follow line on/off | L | D-pad right | D-pad right |
| **Stop** | **Space** or **Esc** | **B** | **Circle** |

## Status and safety

Version 18 was checked on simulated robots and controllers, **not on real hardware**. For your first drive, lift the wheels off the floor and keep Space within reach. If you try it on a real kit, please open an issue and say what worked and what did not.

Most kits brake by themselves if the connection drops. WeDo 2.0, NXT, the DUPLO train and train motors on the City hub may keep going, so stay close to them. On the first WeDo, pull the USB cable if a motor keeps running.

## How it reaches the robots

The program runs entirely in the browser and uses WebHID, Web Serial, Web Bluetooth and the Gamepad API. Your settings, lines and photos are stored in your own browser.

## License

[MIT](LICENSE), © 2026 DisMan91. The fonts and MicroPython inside the program keep their own licenses, listed below.

## Credits

- Fonts: Barlow and Silkscreen, SIL Open Font License 1.1
- The Nezha receiver file contains MicroPython for micro:bit, MIT License

LEGO, MINDSTORMS, SPIKE, WeDo, BOOST, Technic and DUPLO are trademarks of the LEGO Group. MATRIX, Nezha and micro:bit belong to their owners. None of them sponsors or endorses this project.
