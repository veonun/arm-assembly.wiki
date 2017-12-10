## Arm registers assignment
Given the function for finding the largest value in an array use ARM cross compiler as shown above to generate the assembly corresponding to the C source code (3p).
### max.c
```sh
int max(int *m, int count) {
      int largest = -99999;
      int i;
      for (i = 0; i < count; i++) {
          if (m[i] > largest) {
              largest = m[i];
          }
      }
      return largest;
 }
```
### max.s
```sh
	.arch armv5t
	.fpu softvfp
	.eabi_attribute 20, 1
	.eabi_attribute 21, 1
	.eabi_attribute 23, 3
	.eabi_attribute 24, 1
	.eabi_attribute 25, 1
	.eabi_attribute 26, 2
	.eabi_attribute 30, 1
	.eabi_attribute 34, 0
	.eabi_attribute 18, 4
	.file	"datemax.c"
	.text
	.align	2
	.global	max
	.syntax unified
	.arm
	.type	max, %function
max:
	@ args = 0, pretend = 0, frame = 0
	@ frame_needed = 0, uses_anonymous_args = 0
	@ link register save eliminated.
	cmp	r1, #0
	ble	.L4
	mov	r3, r0
	add	r1, r0, r1, lsl #2
	ldr	r0, .L6
.L3:
	ldr	r2, [r3], #4
	cmp	r0, r2
	movlt	r0, r2
	cmp	r3, r1
	bne	.L3
	bx	lr
.L4:
	ldr	r0, .L6
	bx	lr
.L7:
	.align	2
.L6:
	.word	-99999
	.size	max, .-max
	.align	2
	.global	main
	.syntax unified
	.arm
	.type	main, %function
main:
	@ args = 0, pretend = 0, frame = 0
	@ frame_needed = 0, uses_anonymous_args = 0
	@ link register save eliminated.
	mov	r0, #0
	bx	lr
	.size	main, .-main
	.ident	"GCC: (Ubuntu/Linaro 5.4.0-6ubuntu1~16.04.4) 5.4.0 20160609"
	.section	.note.GNU-stack,"",%progbits
```
Remove the compiler hints,analyze and comment the assembly as shown above (3p).
```sh
max:
        @ args = 0, pretend = 0, frame = 0
        @ frame_needed = 0, uses_anonymous_args = 0
        @ link register save eliminated.
        mov r2, #0   /* r2=0 */
        ldr r3, .L6  /*load initialized value -99999 into R3 i.e. r3=-99999*/
.L2:
        cmp r2, r1  /*compare values in r2 and r1*/
        bge .L5     /*if value is greater than or equal branch to loop 5*/
        ldr ip, [r0, r2, lsl #2]  /*load ip with memory [r0, r2, lsl #2]*/
                                 /*r0+((r2 logical shift left by 2 bits)) to r0 */
         add r2, r2, #1    /*r2=r2+1 */
         cmp r3, ip        /*compare r3 with ip(intra-Procedure-call scratch register)*/
         movlt r3, ip      /*mov ip if less than r3 to r3*/
         b .L2             /*branch  back to label 2*/
.L5:
         mov r0, r3        /*move r3 to r0 that is r0=r3 */
         bx lr            /*return from function call ,pc = lr, lr is the link register*/
.L7:
        .align 2        /*now aligned on 2-byte boundary*/
.L6:
        .word -99999   /*initialized value*/
```
Use your day of birth, month of birth, current hour, minute, second as arguments as array values and follow the instructions, what values are left in the registers and top of the stack after each instruction finishes? Use the table from here as a template (3p).
Please find filled in templates with values [Here](https://docs.google.com/spreadsheets/d/1XCkc-YasZjD067T4gzh0ck1-7xH2dx48ubhtPaeg19w/edit?usp=sharing).

Optional/extra: Elaborate step by step what happens in the processor: what instruction
is being executed and what values are left in registers after instruction finishes? (1p)
```sh
int max(int *m, int count) {
      int largest = -99999;            //r3=-99999
      int i;
      for (i = 0; i < count; i++) {    //loops through the values in the array
          if (m[i] > largest) {        //in arm instructions its were values are compared cmp r2, r1 
                                       //if the array value i.e r1>= R2 the register moves to loop five and its done
              largest = m[i];        //otherwise if less goes through the process until the largest array is returned
          }
      }
      return largest;
 }
```
arm instructions for code
```sh
max:
        @ args = 0, pretend = 0, frame = 0
        @ frame_needed = 0, uses_anonymous_args = 0
        @ link register save eliminated.
         mov r2, #0 //r2=0
         ldr r3, .L6 //load initialized value -99999 into R3
.L2:
         cmp r2, r1 //compare values in r2 and r1
         bge .L5 //if value is greater than or equal branch to loop 5****
         ldr ip, [r0, r2, lsl #2] //load ip from memory I.e ip=memory [r0, r2, lsl #2]
         add r2, r2, #1 //r2=r2+1
         cmp r3, ip //compare r3 with ip(intra-Procedure-call scratch register)
         movlt r3, ip //mov ip if less than r3 to r3
         b .L2 //branch to label 2****
.L5:
         mov r0, r3 //move r3 to r0 that is r0=r3
         bx lr //return from function call ,pc = lr, lr is the link register*/
.L7:
        .align 2 //now aligned on 2-byte boundary
.L6:
        .word -99999 //initialized value

```
Optional/extra: Recompile with different optimization levels: [-Os](https://github.com/veonun/arm-assembly/blob/master/datemax.s), [-O0](https://github.com/veonun/arm-assembly/blob/master/datemax00.s), [-O1](https://github.com/veonun/arm-assembly/blob/master/datemax01.s), [-O2](https://github.com/veonun/arm-assembly/blob/master/datemax02.s) and
[-O3](https://github.com/veonun/arm-assembly/blob/master/datemax03.s).
What differences did you notice? (1p)
As the optimization levels increased so did the difference between the arm instructions generated and the C source code.The optimization level with the most lines of arm assembly instructions was [-O0](https://github.com/veonun/arm-assembly/blob/master/datemax00.s), from 01 the lines of instruction reduced and remained constant till [-03](https://github.com/veonun/arm-assembly/blob/master/datemax03.s). This was due to the instructions being  omitted or reduced especially the ones controlling when the loop ends and also because the initialized array values were also omitted.
```sh
The optimization that greatly corresponded to the source code was the one with -O0 level
And one could even see the initialized array values as below unlike in other optimization levels
.LC0:
		.word	18
		.word	3
		.word	1
		.word	0
		.word	1



```

Optional/extra: Rewrite the function in assembly with NEON instructions. How much speed
boost did you gain? (+10p)
### Neon intrinsic for finding largest value in array
[neon intrisics](http://gcc.gnu.org/onlinedocs/gcc-4.7.0/gcc/ARM-NEON-Intrinsics.html)
```sh
to do...
```
### Neon generated instructions from max.c
```sh
.arch armv5t
	.fpu neon
	.eabi_attribute 20, 1
	.eabi_attribute 21, 1
	.eabi_attribute 23, 3
	.eabi_attribute 24, 1
	.eabi_attribute 25, 1
	.eabi_attribute 26, 2
	.eabi_attribute 30, 6
	.eabi_attribute 34, 0
	.eabi_attribute 18, 4
	.file	"datemax.c"
	.text
	.align	2
	.global	max
	.syntax unified
	.arm
	.type	max, %function
max:
	@ args = 0, pretend = 0, frame = 16
	@ frame_needed = 1, uses_anonymous_args = 0
	@ link register save eliminated.
	str	fp, [sp, #-4]!
	add	fp, sp, #0
	sub	sp, sp, #20
	str	r0, [fp, #-16]
	str	r1, [fp, #-20]
	ldr	r3, .L6
	str	r3, [fp, #-12]
	mov	r3, #0
	str	r3, [fp, #-8]
	b	.L2
.L4:
	ldr	r3, [fp, #-8]
	lsl	r3, r3, #2
	ldr	r2, [fp, #-16]
	add	r3, r2, r3
	ldr	r2, [r3]
	ldr	r3, [fp, #-12]
	cmp	r2, r3
	ble	.L3
	ldr	r3, [fp, #-8]
	lsl	r3, r3, #2
	ldr	r2, [fp, #-16]
	add	r3, r2, r3
	ldr	r3, [r3]
	str	r3, [fp, #-12]
.L3:
	ldr	r3, [fp, #-8]
	add	r3, r3, #1
	str	r3, [fp, #-8]
.L2:
	ldr	r2, [fp, #-8]
	ldr	r3, [fp, #-20]
	cmp	r2, r3
	blt	.L4
	ldr	r3, [fp, #-12]
	mov	r0, r3
	sub	sp, fp, #0
	@ sp needed
	ldr	fp, [sp], #4
	bx	lr
.L7:
	.align	2
.L6:
	.word	-99999
	.size	max, .-max
	.section	.rodata
	.align	2
.LC0:
	.word	18
	.word	3
	.word	1
	.word	0
	.word	1
	.text
	.align	2
	.global	main
	.syntax unified
	.arm
	.type	main, %function
main:
	@ args = 0, pretend = 0, frame = 24
	@ frame_needed = 1, uses_anonymous_args = 0
	push	{fp, lr}
	add	fp, sp, #4
	sub	sp, sp, #24
	ldr	r3, .L11
	ldr	r3, [r3]
	str	r3, [fp, #-8]
	ldr	r3, .L11+4
	sub	ip, fp, #28
	mov	lr, r3
	ldmia	lr!, {r0, r1, r2, r3}
	stmia	ip!, {r0, r1, r2, r3}
	ldr	r3, [lr]
	str	r3, [ip]
	sub	r3, fp, #28
	mov	r1, #5
	mov	r0, r3
	bl	max
	mov	r3, #0
	mov	r0, r3
	ldr	r3, .L11
	ldr	r2, [fp, #-8]
	ldr	r3, [r3]
	cmp	r2, r3
	beq	.L10
	bl	__stack_chk_fail
.L10:
	sub	sp, fp, #4
	@ sp needed
	pop	{fp, pc}
.L12:
	.align	2
.L11:
	.word	__stack_chk_guard
	.word	.LC0
	.size	main, .-main
	.ident	"GCC: (Ubuntu/Linaro 5.4.0-6ubuntu1~16.04.4) 5.4.0 20160609"
	.section	.note.GNU-stack,"",%progbits
```
****Optional/extra: What is the space complexity of the algorithm? What is the time complexity of the algorithm? Explain! (+4p)****
```sh
int max(int *m, int count) {
      int largest = -99999;
      int i;
      for (i = 0; i < count; i++) {         //one for loop with increment of i
          if (m[i] > largest) {
              largest = m[i];
          }
      }
      return largest;
 }
```

Space complexity of an algorithm is the total amount of space or computer memory required by an algorithm 
to complete its execution that is to run as a function of the length of the input. The computer memory being 
the data space required to store the all variables and constants of different data types.
The space complexity of the function above at any one time is **O(1)**

Time complexity of an algorithm is the total amount of time required by an algorithm to complete its execution 
and its analysis is dependent on looking at the different input data values.
The time complexity of above function is ****O(n)**** since it has one for loop with values being incremented.










