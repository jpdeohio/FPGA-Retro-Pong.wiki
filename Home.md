* # FPGA Retro Pong

**ECE 287 – Digital Systems Design**  
**Juan Pablo Ortega Acosta**

## 1. Problem description and background

This project is a recreation of the classic Pong arcade game using Verilog on a DE1-SoC FPGA. The idea was to use the digital design concepts covered in class to create a game that could be played on a real monitor using the buttons and switches on the board.

The game supports two players or one player against the computer. It has normal and fast modes, a pause option, and a score displayed on both the monitor and the seven-segment displays. The first player to reach five points wins. The green-on-black graphics are inspired by older arcade displays.

Pong is a two-dimensional arcade game in which two paddles return a moving ball. In this implementation, the challenge is to generate the video signal, draw the objects, update their positions and detect collisions using digital logic on an FPGA rather than a software game engine. VGA timing and synchronous registers provide the foundation for the design.

## 2. Controls

| Control | Function |
| --- | --- |
| KEY3 / KEY2 | Move the left paddle up / down |
| KEY1 / KEY0 | Move the right paddle up / down in two-player mode |
| SW0 | Reset (up); run (down) |
| SW1 | Computer opponent (up); two players (down) |
| SW2 | Pause (up); resume (down) |
| SW3 | Fast mode (up); normal mode (down) |
| HEX1 / HEX0 | Left / right player score |

## 3. Design: graphics and animation

The graphics are generated directly in Verilog. There are no image files, sprites, or framebuffers. The animation can be broken down into the following steps.

### 1. Generate the VGA timing

The board has a 50 MHz system clock. In `vga_timing.v`, the clock is divided by two to produce a 25 MHz pixel clock. Two counters keep track of the horizontal (`x`) and vertical (`y`) pixel coordinates and generate the horizontal and vertical synchronization signals.

The counters cover a total of 800 × 525 pixel periods per frame, including the blanking intervals. Only the first 640 × 480 pixels are visible. This gives a refresh rate of approximately 59.5 frames per second:

`25,000,000 / (800 × 525) ≈ 59.52 Hz`

### 2. Draw the ball and paddles

The ball is a 10 × 10 pixel square. Its upper-left corner is stored in two 10-bit registers, `ball_x` and `ball_y`. On reset, these registers are set to 315 and 235, placing the ball in the center of the screen.

The drawing module (`pong_draw.v`) compares the current VGA pixel coordinates with the boundaries of the ball:

```verilog
if (state != 2'd2 && x >= ball_x && x < ball_x + 10 &&
    y >= ball_y && y < ball_y + 10)
    {red,green,blue} = FOREGROUND;
```

If the current pixel is inside the square, its RGB output is set to the foreground color. The default background is black. The same idea is used for the two paddles, which are 12 × 80 pixels. Their horizontal positions are fixed, while `left_y` and `right_y` control their vertical positions.

### 3. Calculate the next position

In `pong_game.v`, the next position is calculated using addition and subtraction. Two one-bit registers, `go_right` and `go_down`, store the horizontal and vertical directions of the ball.

```verilog
nx = ball_x;
ny = ball_y;
if (go_right) nx = nx + speed_x;
else nx = nx - speed_x;
if (go_down) ny = ny + speed_y;
else ny = ny - speed_y;
```

Increasing X moves the ball to the right, and increasing Y moves it down. The paddles move vertically using the same principle, based on the input buttons or the computer's movement logic. Their positions are limited so they stay inside the court.

| Movement (pixels per frame) | Normal | Fast |
| --- | ---: | ---: |
| Ball, horizontal | 5 | 7 |
| Ball, vertical | 3 | 4 |
| Human paddle | 8 | 11 |
| Computer paddle | 5 | 7 |

### 4. Update the registers once per frame

Updating the ball position on every 50 MHz clock cycle would make the game far too fast. To control the animation, the VGA timing module generates a signal called `frame_tick`:

```verilog
assign frame_tick = pixel_clk && x == 0 && y == 480 && !reset;
```

This signal is active for one system-clock cycle per video frame, during vertical blanking. The game logic uses it as an enable to update the position registers on the rising edge of the system clock, provided the game is not paused.

For example, when the ball is moving down and to the right in normal mode, its upper-left coordinates change as follows:

| Frame | X | Y |
| --- | ---: | ---: |
| 0 | 315 | 235 |
| 1 | 320 | 238 |
| 2 | 325 | 241 |
| 3 | 330 | 244 |

The drawing module then uses the updated coordinates to generate the next visible frame. The previous position is no longer drawn as the ball. Repeating this process about 60 times per second creates continuous-looking movement. Both paddles and the ball use the same frame update signal.

### 5. Handle collisions and scoring

The game compares the next ball position with the walls and paddle boundaries. A wall collision changes the vertical direction, while a paddle collision changes the horizontal direction. Hitting near the top or bottom of a paddle can also change the vertical direction of the ball.

If the ball passes a paddle and goes outside the court horizontally, the other player receives a point. The ball returns to the center, and the next rally begins after a short delay, unless someone has reached five points.

## 4. Game states

A finite state machine in `pong_game.v` controls the game:

| State | Function |
| --- | --- |
| `SERVE` | Keep the ball at the center for 60 frames while allowing the paddles to move. |
| `PLAY` | Update movement, check collisions, and keep track of the scores. |
| `GAME_OVER` | Stop movement when a player reaches five points. |

The game starts in `SERVE`, switches to `PLAY`, and returns to `SERVE` after a point if neither player has won. The reset switch starts a new game from any state. A pause switch temporarily stops the updates without changing the current game state.

## 5. Computer opponent

The computer opponent uses simple rule-based logic rather than machine learning. When the ball is moving toward the right paddle and its X coordinate reaches 350, the computer starts tracking its vertical position. Otherwise, its target is the center of the screen.

A three-bit counter updates the stored target once every eight frames (about 134 ms between updates). The computer moves up or down by comparing this target with the center of its paddle. It does not move when the difference is within eight pixels.

To make the computer beatable, its paddle moves more slowly than a human-controlled paddle, and its tracking target has a small offset of 12 pixels in either direction depending on the score. These limits allow it to return shots without following the ball perfectly.

## 6. Project files

| File | Purpose |
| --- | --- |
| `Pong.v` | Top-level module connecting the board inputs, game logic, graphics and displays. |
| `vga_timing.v` | Pixel clock, VGA counters, synchronization signals and frame tick. |
| `pong_game.v` | Game states, position registers, movement, collisions, computer opponent and scoring. |
| `pong_draw.v` | Combinational logic for drawing the ball, paddles, court and scoreboard. |
| `seven_segment.v` | Decoder for the score digits. |
| `Pong.qpf` | Quartus project file. |
| `Pong.qsf` | FPGA device settings, source files and pin assignments. |
| `Pong.sdc` | Timing constraints. |

Source code walkthrough: [VGA timing and frame tick](https://github.com/jpdeohio/FPGA-Retro-Pong/blob/main/vga_timing.v#L10-L30), [drawing the ball and paddles](https://github.com/jpdeohio/FPGA-Retro-Pong/blob/main/pong_draw.v#L41-L58), [movement and collisions](https://github.com/jpdeohio/FPGA-Retro-Pong/blob/main/pong_game.v#L68-L128), [game state and register updates](https://github.com/jpdeohio/FPGA-Retro-Pong/blob/main/pong_game.v#L130-L153), and [computer opponent](https://github.com/jpdeohio/FPGA-Retro-Pong/blob/main/pong_game.v#L17-L66). These links refer to the supplied final version; line positions may differ if the repository files have been edited.

The main concepts used in the project are finite state machines, counters, registers, comparators, combinational and sequential logic, arithmetic operations, and seven-segment decoders.

## 7. Running and extending the project

**Hardware:** Terasic DE1-SoC (Cyclone V 5CSEMA5F31C6), VGA monitor and USB programming connection.  
**Software:** Quartus Prime with Cyclone V device support.

1. Open `Pong.qpf` in Quartus Prime. The top-level entity is `Pong`.
2. Select **Processing > Start Compilation**.
3. Connect and power on the FPGA board and VGA monitor.
4. Open **Tools > Programmer** and select the DE-SoC / USB-Blaster hardware in JTAG mode.
5. Use **Auto Detect** if needed, assign `output_files/Pong.sof` to the FPGA device (not the HPS), and check **Program/Configure**.
6. Click **Start**. After programming succeeds, move SW0 up and back down to start the game.

The graphics can also be changed to gray on black by setting `CLASSIC_GRAY` to `1` in `pong_draw.v` and recompiling.

## 8. Testing and results

The game was compiled in Quartus, programmed onto the DE1-SoC, and played on a VGA monitor. The movement, colors and computer difficulty were adjusted during hardware testing to improve the gameplay in both speed modes.

A separate simulation testbench (`tests/tb_pong.v`) was prepared for checking game logic and VGA timing. It is not required to compile or play the game. The reported validation is based on physical FPGA testing; completed testbench simulations are not claimed here.

During hardware testing, the first version of the computer opponent struggled to keep up with the ball in fast mode. Increasing its speed made the next version too difficult for the human player. The final version increased human paddle speed and used a slower computer paddle with delayed target updates and a small aiming offset. The final version was played on the FPGA and the gameplay was judged satisfactory during testing. The speed values above are configured design parameters, not measured performance statistics. No measured FPGA resource utilization, timing slack or win-rate statistics are reported here.

A classmate extending the project can change the speed constants and computer tracking parameters in `pong_game.v`, or the color constants in `pong_draw.v`, without changing the VGA pin assignments. For an additional game state, the state definitions and sequential state logic in `pong_game.v` would need to be extended. Recompile and test each change on the board before combining changes.

## 9. Project demonstration

A video of the working game was recorded during hardware testing. The demonstration is available here:

[Watch the FPGA Retro Pong project demo on YouTube](https://youtube.com/shorts/OH-NGxj-pBw?feature=share)

## 10. Conclusion

The project demonstrates how a playable arcade game can be implemented with digital logic. VGA counters identify each pixel, combinational comparisons determine its color, and a frame-tick signal controls when the position registers change. The finite state machine coordinates serving, gameplay and the end of a match. The final design was programmed and played on the DE1-SoC. The main improvement during testing was balancing the computer opponent and human paddle speeds, while keeping the graphics and hardware design simple.

## 11. References and acknowledgments

- [Terasic DE1-SoC User Manual](https://www.mouser.com/datasheet/2/598/Terasic_DE1-SoC_User_manual_0C0D-531691.pdf)
- ECE 287 Digital Systems Design course materials and labs: background in Verilog, finite state machines, counters, and seven-segment decoding. [Course website](http://www.drpeterjamieson.com/teaching.html).
Welcome to the FPGA-Retro-Pong wiki!
