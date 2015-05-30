# Reflex Test Specifications

## Background
Test-driven development (TDD) has been implemented in software engineering with great success for many years. However, the ideas of Agile, Continuous Integration, and TDD have faced many challenges in the embedded computing world. In the embedded space, where devices features and visibility are limited, it is often difficult to create a clean, modular, and testable architecture.

One proposed solution is the [Model-Conductor-Hardware (MCH) architecture](https://atomicobject.com/uploadedImages/archive/files/ESC-413Paper_KarleskyWilliams.pdf). By adapting the common Model-View-Presenter architecture for user-interface design into the embedded space, the MCH architecture hopes to enable test-driven development and continuous integration even with low-level software design.

## Objectives
In this project, we have two primary objectives:
  1. Test the MCH Architecture by following TDD principles while implementing an embedded C game.
  2. Create a well-tested, extendable reflex game that can be utilized by schools as an interactive STEM display.

## Project Description
### Hardware Platform
The Embedded Reflex Test has been designed for the [Digilent ZYBO Board](https://www.digilentinc.com/Products/Detail.cfm?Prod=ZYBO). We've implemented an MicroBlaze softprocessor, AXI Interval Timers, and various GPIO options as our hardware platform. The bitfile used is included in the repository. The FPGA platform was chosen because of the familiarity students at our university have with it.

### Software Behavior
The reflex test provided in this repository will only interface with 4 LEDs and 4 buttons. However, the software architecture is set up so that extending the game to many LEDs and buttons would not be difficult.

The gameplay will follows this format:
  1. The user starts the game by holding any of the buttons for 5 seconds.
    * This inscruction will be displayed to the user.
  2. The reflex test will then randomly iluminate an LED, and start a timer.
  3. Time will run until the user pushes the button that corresponds with the illuminated LED.
    * Incorrect button pushes are recorded, as will disqualify the score from being saved to the high score list.
  4. Once the user pushes the corresponding button, the timer is stopped and the value is saved.
  5. Steps 2-4 will be repeated for a total sequence of 10 LEDs, with 1 second between flashes.
  6. At the completion of the full sequence, the maximum, minimum, and average response times will be displayed to the user, along with the # of misses, and the average score will be saved.
  7. The game will maintain a list of the top 10 high scores (sorted by fastest response time).
  8. The game will then reset and update the high scores if necessary.

### Additional Requirements
  * The response times must have millisecond accuracy.
  * If a user quits the game in the middle (and thus never pushes a button), the game will reset to it's start state after 5 seconds.
  * The game must be able to run indefinitely.
