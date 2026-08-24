
# Arduino Memory Game

This is my second Arduino project in my journey to learn electronics. The first project of mine, a *reaction time game*, taught me basic but important stuff like sufficient *C++ knowledge*, how *breadboards* and *buttons* work, and what *pull-up resistors* are. The circuit here was relatively easy to make to. Anyways, I'm quite proud of it, so here it is!


## What it Does

This is a simple memory game. The 4 LED's will light up in some sequence, and the player must press the buttons in the same sequence. For easy usage, the LED's and buttons are organized by color (red, green, blue, and yellow). The game will start with just 1 LED on level 1, and with each new level, the sequence will become 1 longer. The max level is 64 (because I don't want to mess with dynamicly-sized arrays in hardware ever).

## Demo

Here is the Demo:
[Video Demo](./demo.mp4)

Here is the [Wokwi Project Link](https://wokwi.com/projects/472911568962565121).

## Hardware

- Arduino Uno
- Breadboard
- 4 LED's (red, green, blue, yellow)
- 4 6mm Pushbuttons (red, green, blue, yellow)
- 4 220 Ohm Resisters (resisters for LED's)
- 4 10k Ohm Resisters (pullup resisters for buttons)
- 23 Jumper Wires

![Diagram of the project](./wiring.png)

## Replicating

To flash the project onto an actual Arduino Uno, follow these instructions:

1. Install PlatformIO
2. Clone the source code into VS Code
3. Connect an Arduino Uno to your computer
4. Upload to the Arduino via PlatformIO by running `pio run --target upload`
5. Begin the Serial monitor by running: `pio device monitor`

**NOTE**: I don't have an actual Arduino Uno or *any* hardware for that matter, so I couldn't test this in real life unfortunately. Hopefully, by doing enough Stardance projects, I can get a real board!

## Bill of Materials

See the `BOM.csv` file for the details, or look at the **Hardware List** up above.

## Development Process

The first half of this project was made before knowing about **Stardance**, so I did not track the building of the circuit or writing the code. Fortunately, I can still log the time it takes to clean this repo up into something professional and shipable rather than a small dumb simulation of mine. That is, there's still valid learning to be done. Still, I'll describe the parts I couldn't log. If you want to see the *Git history*, please checkout the [original repository](https://github.com/MatthewW07/Embedded-Lab/tree/main/Arduino-Memory-Game).

**Building the Circuit:** Since this is my second Arduino project, I already knew the basic basics. That is, I now knew how a breadboard works, what pullup resisters do, and how Wokwi pushbuttons work. Therefore, making the circuit was relatively easy, and I think it looks quite nice The thing that could maybe be improved is the fact that it requires 23 separate wires. 

**Programming the Arduino:** The real challenge of this project was the code. I'm a *Python* guy, not a *C++* guy. However, after my first project (See the [Arduino-Reaction-Time](https://github.com/MatthewW07/Embedded-Lab/tree/main/Arduino-Reaction-Time-Game) project of mine), I picked up on how to do basic stuff like setting output pin voltages and detecting input pin voltages. However, because of my lack of experience in *C++*, I had to ask ChatGPT how to improve my code. I was mainly looking for conventions I should be aware of, like how to *name* things (I used `camelCase`) and what *object types* to use (I used `byte` instead of `int` because everything is so very small). However, it also suggested other things, like storing the previous LED sequence to use again, which is how the standard memory game works. In the end, the code seems very nice.

**Shipping:** This is the less-fun-but-still-important part because simulated hardware projects should be easy to translate into actual hardware. The first part was just cleaning the repo, which is quite easy. For this step, I made the `BOM.csv` (Bill of Materials), put things in a `firmware/` folder, and deleted unnecessary files.




