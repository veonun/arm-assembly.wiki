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
	bx	lr                 //return from function call
```
### findmax.c
Use your day of birth, month of birth, current hour, minute, second as arguments as array values 

```sh
#include <stdio.h>
     
int main() {
	int nums[5] = {18,3,1,0,1};
        max(nums, 5);
     
 }
```
### Analyze findmax.s
Generated arm assembly instructions from code above findmax.c
```sh
main:
	push	{r4, lr}
	sub	sp, sp, #24
	mov	ip, sp
	ldr	r4, .L5
	ldr	lr, .L5+4
	ldr	r3, [r4]
	str	r3, [sp, #20]
	ldmia	lr!, {r0, r1, r2, r3}
	stmia	ip!, {r0, r1, r2, r3}
	ldr	r3, [lr]
	mov	r1, #5
	mov	r0, sp
	str	r3, [ip]
	bl	max
	ldr	r2, [sp, #20]
	ldr	r3, [r4]
	cmp	r2, r3
	beq	.L2
	bl	__stack_chk_fail
.L2:
	mov	r0, #0
	add	sp, sp, #24
	@ sp needed
	pop	{r4, pc}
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
	.word	18
	.word	3
	.word	1
	.word	0
	.word	1

```
