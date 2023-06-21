 
## code ideas to rotate an object on a 2d screen
points that need correction or clarification.

Z Value Check

```
  ; Calculate depth
  LD A, C ; Z value
  AND A ; Check if Z is negative
  JR NZ, NEGATIVE_Z ; Jump if Z is negative
```

The AND operation you used will not correctly check if Z is negative. If you want to check if Z is negative, you should use the BIT instruction.

Loading value from (HL)

```
  LD BC, (HL) ; Load rotation value from table
  ADD HL, BC ; Calculate new table offset
  LD E, (HL)

```


## revised version 


```
ORG 8000h ; Program start address

; Variables
X DW 0 ; X coordinate
Y DW 0 ; Y coordinate
Z DW 0 ; Z coordinate

; Main program
START:
  LD HL, (X) ; Load X coordinate
  LD DE, (Y) ; Load Y coordinate
  LD BC, (Z) ; Load Z coordinate

  ; Calculate depth
  LD A, C ; Z value
  BIT 7, A ; Check if Z is negative
  JR NZ, NEGATIVE_Z ; Jump if Z is negative
  LD HL, 0100h ; Depth factor for positive Z
  JP CALCULATE_DEPTH ; Calculate depth and continue
NEGATIVE_Z:
  LD HL, 0FF00h ; Depth factor for negative Z
CALCULATE_DEPTH:
  ADD HL, HL ; Depth = 2^Z
  LD DE, HL ; Store depth in DE register
  LD HL, (X) ; Load X coordinate
  ADD HL, DE ; Add depth to X
  LD DE, HL ; Store result in DE register

  ; Perform rotation around X axis (10 degrees)
  LD A, E ; X value
  CP 0 ; Check if X is negative
  JR NZ, NEGATIVE_X ; Jump if X is negative
  LD HL, SIN_TABLE ; Load sin(10 degrees) value for positive X
  JP ROTATE_X ; Perform rotation and continue
NEGATIVE_X:
  LD HL, NEG_SIN_TABLE ; Load sin(-10 degrees) value for negative X
ROTATE_X:
  LD DE, (HL) ; Store sin value in DE register
  LD HL, (Y) ; Load Y coordinate
  ADD HL, DE ; Add sin value to Y

  ; Perform rotation around Y axis (10 degrees)
  LD A, D ; Get lower byte of sin value
  CP 0 ; Check if sin value is negative
  JR NZ, NEGATIVE_SIN ; Jump if sin value is negative
  LD HL, COS_TABLE ; Load cos(10 degrees) value for positive sin
  JP ROTATE_Y ; Perform rotation and continue
NEGATIVE_SIN:
  LD HL, NEG_COS_TABLE ; Load cos(-10 degrees) value for negative sin
ROTATE_Y:
  LD DE, (HL) ; Store cos value in DE register
  LD HL, (X) ; Load X coordinate
  ADD HL, DE ; Add cos value to X

  ; Perform rotation around Z axis (10 degrees)
  LD A, C ; Z value
  ADD A, 10 ; Add 10 degrees
  CP 360 ; Check if Z exceeds 360 degrees
  JR C, SKIP_Z_ROTATION ; Jump if Z is within range
  SUB 360 ; Subtract 360 degrees to wrap around
SKIP_Z_ROTATION:
  LD E, A ; Store new Z value in E register
  LD A, E ; Z value
  AND 0E0h ; Get upper 3 bits of Z value
  LD B, A ; Store upper bits in B register
  LD HL, Z_TABLE ; Load Z rotation table
  ADD HL, BC ; Calculate table offset
  LD BC, (HL) ; Load rotation value from table
  ADD HL, BC ; Calculate new table offset
  LD E, (HL) ; Get lower byte of rotation value
  LD HL, (Y) ; Load Y coordinate
  ADD HL, DE ; Add rotation value to Y

  ; Display the point (implement your display routine here)

  HALT ; Halt the program

; Data tables
SIN_TABLE:
  DW 0, 263, 511, 756, 994, 1224, 1439, 1633, 1802, 1941, 2048, 2121, 2159, 2159, 2121, 2048 ; Sin values for 10-degree intervals
COS_TABLE:
  DW 2048, 2121, 2159, 2159, 2121, 2048, 1941, 1802, 1633, 1439, 1224, 994, 756, 511, 263, 0 ; Cos values for 10-degree intervals
NEG_SIN_TABLE:
  DW 0, -263, -511, -756, -994, -1224, -1439, -1633, -1802, -1941, -2048, -2121, -2159, -2159, -2121, -2048 ; Sin values for -10-degree intervals
NEG_COS_TABLE:
  DW -2048, -2121, -2159, -2159, -2121, -2048, -1941, -1802, -1633, -1439, -1224, -994, -756, -511, -263, 0 ; Cos values for -10-degree intervals

; End of program

```

## Key changes:

added parentheses around variable addresses (X, Y, and Z) when loading their values into registers to fetch the value stored in the address, instead of loading the address itself.

The AND operation used to check for negative Z value was replaced by BIT 7, A, which checks the 7th bit of register A, where a 1 indicates a negative number in two's complement form.





## what is in not finished ?
completed portion:


```
  HALT ; Halt the program

; Data tables
SIN_TABLE:
  DW 0, 263, 511, 756, 994, 1224, 1439, 1633, 1802, 1941, 2048, 2121, 2159, 2159, 2121, 2048 ; Sin values for 10-degree intervals
COS_TABLE:
  DW 2048, 2121, 2159, 2159, 2121, 2048, 1941, 1802, 1633, 1439, 1224, 994, 756, 511, 263, 0 ; Cos values for 10-degree intervals
NEG_SIN_TABLE:
  DW 0, -263, -511, -756, -994, -1224, -1439, -1633, -1802, -1941, -2048, -2121, -2159, -2159, -2121, -2048 ; Sin values for -10-degree intervals
NEG_COS_TABLE:
  DW -2048, -2121, -2159, -2159, -2121, -2048, -1941, -1802, -1633, -1439, -1224, -994, -756, -511, -263, 0 ; Cos values for -10-degree intervals
Z_TABLE:
  ; Fill in with your Z rotation values.

; End of program

```

In the revised program, I've added the 'Z_TABLE' which seems to be missing in the original code. You'll need to fill the 'Z_TABLE' with your Z rotation values. Other than that, all other changes have been mentioned in the previous response.





## what will this program do?

The assembly code is for transforming 3D points and performing a rotation around the X, Y, and Z axes by a specific degree. It's using fixed-point math for calculations.

Here is a step by step explanation:

Load the X, Y, Z coordinates into the HL, DE, BC register pairs, respectively.

Then, it calculates the depth depending on the Z value. It checks if the Z value is negative, and depending on that, it sets a depth factor. The depth factor is doubled (simulating a 2^Z operation).

Afterward, it performs rotation around the X-axis by adding the sine value of a 10-degree interval (positive or negative, depending on X's value) to the X coordinate.

Next, it performs rotation around the Y-axis by adding the cosine value of a 10-degree interval (positive or negative, depending on the previous sine value) to the X coordinate.

Then it modifies the Z value by adding 10 to it and wrapping it around if it exceeds 360 degrees.

Based on the modified Z value, it adds a specific rotation value (obtained from the Z_TABLE) to the Y coordinate.

Finally, there is a placeholder for a display routine. This part of the code would actually put the result on screen, and it depends on the specific system where the program runs.

Please note that you need to implement the Z rotation table (Z_TABLE) and a display routine to complete the program.
Implementation specifics will depend on your system configuration and the exact requirements of your application. However, general direction .

Implementing the Z rotation table (Z_TABLE):
The Z rotation table should contain precalculated rotation values for Z axis. You would populate it with values based on the rotation formula around the Z axis:

```
x' = x * cos(theta) - y * sin(theta)
y' = x * sin(theta) + y * cos(theta)
```
Since we're working with a low-level assembly language, you might want to use a lookup table with precalculated sine and cosine values for different angles (similar to your existing SIN_TABLE and COS_TABLE). You could generate these values using a high-level language like Python or JavaScript, then hardcode the results into your assembly program.

Note that you will need to choose a fixed-point representation for these values, since typical microprocessors of the type you're writing assembly code for do not support floating point operations.

## Implementing the display routine:
This entirely depends on your system configuration. This routine's purpose is to display or store the newly computed X and Y coordinates after the rotation transformation.

If you're working on a graphical application, you might need to map these coordinates to your screen resolution, which involves translating and scaling the coordinates appropriately. The display routine would then plot the point at the transformed coordinates on your display.

If you're working on a text-based environment, your display routine might be as simple as printing the X and Y coordinates to the console.

As an example, a very simple pseudo-assembly display routine might look something like this:

```
DISPLAY_ROUTINE:
  ; Convert coordinates to string
  CALL ConvertToString, X
  CALL ConvertToString, Y
  
  ; Print coordinates
  CALL Print, X
  CALL Print, Y
  
  RET
```
In this example, ConvertToString would be a routine that converts a numeric value into a string of characters, and Print would output a string of characters to the console.

Please remember to adapt these suggestions to fit your exact system and requirements, and be aware that you might need to adjust the details depending on the exact capabilities and instruction set of your microprocessor.


## out put to an array of 8x8x8 leds, what z80 code changes are suggested ?

If you're using a 3D 8x8x8 LED cube to display your output, each LED corresponds to a set of X, Y, Z coordinates in a 3-dimensional space, where each coordinate ranges from 0 to 7.

Your assembly program's job will then be to calculate which LED needs to be lit up after the transformations have been performed.

It's important to note that the Z coordinate also has significance in a 3D LED cube, unlike a 2D screen where only X and Y matter. Therefore, your program will also need to calculate the final Z coordinate after transformations.

Also, depending on the hardware design of your LED cube, there will be a specific way to address each LED, and it may not be as simple as just outputting the X, Y, Z coordinates. You may need to convert these coordinates into the specific address or signal that corresponds to the desired LED in the cube.

Here is a general example of how you might want to modify your assembly program. I will assume a hypothetical output routine OUTPUT_TO_LED that takes an (X, Y, Z) coordinate and lights up the corresponding LED in the cube.

```
; (Calculate transformations here...)

; Prepare for output to LED cube
LD A, E ; Load X coordinate into A
OUT (X_PORT), A ; Output X coordinate to X_PORT
LD A, D ; Load Y coordinate into A
OUT (Y_PORT), A ; Output Y coordinate to Y_PORT
LD A, C ; Load Z coordinate into A
OUT (Z_PORT), A ; Output Z coordinate to Z_PORT

; Output to LED cube
CALL OUTPUT_TO_LED

HALT ; Halt the program
```

In this example, X_PORT, Y_PORT and Z_PORT would be the I/O port addresses for outputting the X, Y, and Z coordinates, respectively, to your LED cube. OUTPUT_TO_LED would be a routine that lights up the LED at the given (X, Y, Z) coordinate.

This is a very general example and your actual implementation will depend heavily on the specifics of your hardware design and your exact requirements. You might also need to implement additional logic for clearing previously lit LEDs, handling out-of-bounds coordinates, etc.










## Iterate
- more led effects
- read photoresistor via Schmidt or ADC and input into the mixing table, use hand to control light 
- induce feedback loops, chaos cct etc
- superposition code behaviour thru mixing matrix
- 3d tetris
- use 5 https://github.com/SteveJustin1963/tec-EYE set into a cube, then feed this into the outer 5 layers of the 8x8x8 cube, etc
- or anything like this eg x + y + z. 
- In other projects this could be xy coils and luminescence in a crt tube, or xy stepper motor + laser, or xyz robot arm, or telescope control, ...




 ## Ref
- https://www.instructables.com/Led-Cube-8x8x8/
- https://www.keil.com/dd/docs/c51/reg52.h
- https://www.keil.com/support/man/docs/c51/c51_intrins_h.htm