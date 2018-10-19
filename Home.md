Welcome to the MeepJoystick wiki!

##
Pins:

Pins 0 and 1 used by serial library.  
Pins 2 and 3 used by XBee.  
Pins 6-9 are used by the joystick:
* Pin 6 is the "Down" pin on the joystick (zippyy 1, white)
* Pin 7 is the "Right" pin on the joystick (zippyy 2, green)
* Pin 8 is the "Left" pin on the joystick (zippyy 3, red)
* Pin 9 is the "Up" pin on the joystick (zippyy 4, blue)

Pin 10 is used by the speed button.

Pins 11-13 are used by the LED:
* 11=R
* 12=G
* 13=B

Analog pins are used for LCD 
/*================
 * LCD CONNECTIONS:  (note...we're using 4 bit mode here...)
 *   1 to GND
 *   2 to 5V
 *   3 to the contrast control...I did a hardcoded voltage divider.
 *   4 to Arduino digital pin LCD_REG_SEL
 *   5 to GND
 *   6 to Arduino digital pin LCD_ENABLE
 *   7 (no connection)
 *   8 (no connection)
 *   9 (no connection)
 *   10 (no connection)
 *   11 to Arduino  digital pin LCD_D4
 *   12 to Arduino  digital pin LCD_D5
 *   13 to Arduino  digital pin LCD_D6
 *   14 to Arduino  digital pin LCD_D7
 *   15 to 5V
 *   16 to GND
 *====================*/
 
#define LCD_D7         A0 
#define LCD_D6         A1
#define LCD_D5         A2
#define LCD_D4         A3
#define LCD_ENABLE     A4
#define LCD_REG_SEL    A5
