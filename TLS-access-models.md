According to my experiments, there are only two possible TLS access models for PIC-compiled code. 

Let's consider the following C code:

    __thread int tls_int_var;

    int use_tls_int(void) {
       tls_int_var = 0x1234;
    }

Depending upon whether the above code is part of a dynamic executable or a dynamic library, the compiler generates assembly code as below

    mov    %fs:0x0,%rax
    add    0x2006fc(%rip),%rax
    movl   $0x1234,(%rax)

or

    lea    0x2007d4(%rip),%rdi
    callq  ___tls_get_addr@plt
    movl   $0x1234,(%rax)