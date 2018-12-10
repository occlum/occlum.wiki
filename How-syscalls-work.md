
The assembly code is as following:

        // File: syscall_entry-x86_64.S
	#define TD_KERNEL_STACK         $24

	    .global __occlum_syscall
	    .type __occlum_syscall, @function
	// The entry point of Occlum LibOS for x86-64
	__occlum_syscall:
	    // long __occlum_syscall(int num, long arg0, long arg1, long arg2, long arg3, long arg4, long arg5)
	    //      num  - %rdi
	    //      arg0 - %rsi
	    //      arg1 - %rdx
	    //      arg2 - %rcx
	    //      arg3 - %r8
	    //      arg4 - %r9
	    //      arg5 - *0x8(%rsp)

	    // Given by the user, the user-space stack pointer %rsp cannot be trusted.
	    // So we need to check whether %rsp is within the read-write region of the
	    // current data domain
	    bndcl %rsp, %bnd0
	    bndcu %rsp, %bnd0

	    // Save the user-space stack pointer %rsp
	    push %rbp
	    movq %rsp, %rbp

	    // Switch to the kernel stack, whose address can be found in 
	    // %fs:(TD_KERNEL_STACK)
	    movq %fs:(TD_KERNEL_STACK), %rsp

	    // Save the user-space thread pointer, which is in %fs:0
	    pushq %fs:0
	    // Restore the kernel-space thread pointer
	    rdfsbase %r10
	    movq %r10, %fs:0

	    // Pass arg5, which is on user stack; other arguments are in regiters that 
	    // are kept intact
	    pushq 0x8(%rbp)

	    // Call the function to dispatch syscalls
	    // long dispatch_syscall(int num, long arg0, long arg1, long arg2, long 
	    // arg3, long arg4, long arg5)
	    call dispatch_syscall

	    // Restore the user-space thread pointer
	    addq $8, %rsp
	    popq %fs:0

	    // Restore the user-space stack pointer
	    movq %rbp, %rsp
	    popq %rbp

	    // Replace ret with the following instructions that checks 
	    // the target address is a cfi_label before jumping.
	    // %bnd2 = [cfi_label, cfi_label]
	    popq %r10
	    movq (%r10), %r11
	    bndcl %r11, %bnd2
	    bndcu %r11, %bnd2
	    jmpq *%r10
