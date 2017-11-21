# Welcome to the arm-assembly wiki!
## Analyzing arm assembly instructions
### libmax.c


```sh
#include <stdio.h>

 int max(int *m, int count) {
      int largest = &m[0];
      int i;
      for (i = 0; i < count; i++) {
          if (&m[i] > largest) {
              largest = m[i];
          }
      }
      return largest;
 }
```

### Analyze libmax.s
Generated arm assembly instructions from code above libmax.c
```sh
max:
	mov	r3, r0             //r3 = r0
	mov	r2, #0             //r2 = 0
.L2:
	cmp	r2, r1             //compare values in r2 and r1
	bge	.L6                //if value is greater than or equal branch to loop 6
	cmp	r3, r0             //otherwise compare values r3 and r0
	ldrhi	r0, [r3]           //load r3 into r0 that is r0 = memory[r3]
	add	r2, r2, #1         //perform r2 = 0 + 1 which results in 1 being stored to r2
	add	r3, r3, #4         //perform r3 = r3+ 4 which results in being stored to r3
	b	.L2                //branch to loop 2, that is - start the loop again	
.L6:
	bx	lr                 //return from function call ,pc = lr, lr is the link register
```
### findmax.c
Use your day of birth, month of birth, current hour, minute, second as arguments as array values 

```sh
#include <stdio.h>
#include <math.h>
 
int  max(int *m,int count);

int main() {
	int nums[5] = {18,3,1,0,1};
	max(nums, 5);    
 }
```
### Analyze findmax.s
Generated arm assembly instructions from code above findmax.c
```sh
main:
	push	{r4, lr}               /* push r4 and lr*/
	sub	sp, sp, #24            /* 24 bytes local data space on caller stack on top of r4 and lr*/
	mov	ip, sp                 /*copy sp(stack pointer)contents to ip(Intra procedure call scratch register)*/
	ldr	r4, .L5                /*load register r4 from L5 */
	ldr	lr, .L5+4              /*load link register i.e lr from L5 and add 4 */
	ldr	r3, [r4]               /* r3 =memory[r4]*/
	str	r3, [sp, #20]          /*store R3 at memory[sp=20] i.e byte address sp +20 where 20 is the offset*/
	ldmia	lr!, {r0, r1, r2, r3}  /*loads the multiple registers r0-r3 in lr after use of lr,incrementing the                                          
                                         address after each one.meaning lr will be incremented by 16*/
	stmia	ip!, {r0, r1, r2, r3}   /*store multiple registers r0-r3 after use of ip in address ip.that is
                                         stores r0-r3 at the address ip. For each store, a post-increment 
                                        (Increment After) is performed, and the new value (ip+16)*/
	ldr	r3, [lr]                /* load r3 from memory[lr] i.e r3=memory[lr] */
	mov	r1, #5                  /* r1 = 5 */
	mov	r0, sp                  /* r0 = sp(stack pointer) */
	str	r3, [ip]                /* r3 =memory[ip] */
	bl	max                     /*  barnch link with max*/
	ldr	r2, [sp, #20]           /* load r2 from memory[sp=20] */
	ldr	r3, [r4]                /* load r3 from memory[r4] that is r3=memory[r4] */
	cmp	r2, r3                  /* compare r2 to r3 */
	beq	.L2                     /* branch equal L2*/
	bl	__stack_chk_fail        /* terminate a function in case of stack overflow */
.L2:
	mov	r0, #0                   /* r0 = 0 */
	add	sp, sp, #24              /* sp = sp+24  */
	@ sp needed                      /* stack pointer needed */
	pop	{r4, pc}                 /* pop and return from subroutine */
.L6:
	.align	2                        
.L5:
	.word	__stack_chk_guard
	.word	.LANCHOR0
	.size	main, .-main
	.section	.rodata
	.align	2
	.set	.LANCHOR0,. + 0
.LC0:
	
```