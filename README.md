 STM32 DC Motor Control (PWM Basics)

This project is a simple DC motor control example using an STM32 microcontroller.
The goal is to understand how to generate a PWM signal and use it to control the motor speed.

I created this as a first step to learn how timers and PWM work on STM32.

 What this project does

* Generates a PWM signal using TIM1
* Controls the motor speed by changing the duty cycle
* Demonstrates three main states:

  * Full speed
  * Medium speed
  * Motor stopped

The system runs in a loop and automatically switches between these states every 2 seconds.

 How it works:

* Timer 1 (TIM1) is configured to generate a PWM signal
* The duty cycle is controlled using the register:

  * `CCR1` → controls the pulse width
* By changing this value, we control the motor speed:

| State        | CCR1 Value | Behavior      |
| ------------ | ---------- | ------------- |
| High speed   | Max value  | Full speed    |
| Medium speed | Mid value  | Reduced speed |
| Stop         | 0          | Motor OFF     |
TIM1->CCR1 = 99 or 65535;   // 100% full speed
TIM1->CCR1 = 50 or 30000;   // 50% reduced speed
TIM1->CCR1 = 0;    // 0% motor off 
 Hardware used :

* STM32 microcontroller (e.g. STM32F103 / STM32F0)
* DC motor
* Motor driver (L293D / L298N recommended)
* External power supply

 Important note:

The motor should "not be connected directly to the STM32".
Always use a motor driver (like L293D or L298N) to protect the microcontroller.
 How to run the project

1. Open the project in:  STM32CubeIDE

2. Check the configuration:

   * TIM1 enabled
   * PWM channel configured

3. Build and flash the code to your board

4. Observe the motor:

   * It changes speed automatically every 2 seconds

 What I learned

* Basics of "PWM generation on STM32"
* How to configure and use "TIM1"
* How duty cycle affects motor speed
* Difference between direct register control and HAL functions

Notes ;

* This is a simple test project for learning purposes
* You can improve it by adding:

  * Potentiometer for real-time speed control
  * Buttons for manual control
  * LCD display
  * Direction control (H-bridge)
 License:

Free to use for learning and educational purposes.
