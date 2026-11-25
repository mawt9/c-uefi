1) alex@pc:~/c-uefi/m00/topic01$ file build/hello.o 
build/hello.o: ELF 64-bit LSB relocatable, x86-64, version 1 (SYSV), with debug_info, not stripped
alex@pc:~/c-uefi/m00/topic01$ file build/hello
build/hello: ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, BuildID[sha1]=9a2458b1a81da8041712c07c651a7aa112a7b5d8, for GNU/Linux 3.2.0, with debug_info, not stripped

2) alex@pc:~/c-uefi/m00/topic01$ gcc tasks/hello.c -o tasks/hello
tasks/hello.c: In function ‘main’:
tasks/hello.c:5:5: warning: implicit declaration of function ‘printf’ [-Wimplicit-function-declaration]
    5 |     printf("hello, machine\n");
      |     ^~~~~~
tasks/hello.c:1:1: note: include ‘<stdio.h>’ or provide a declaration of ‘printf’
  +++ |+#include <stdio.h>
    1 | // #include <stdio.h>
tasks/hello.c:5:5: warning: incompatible implicit declaration of built-in function ‘printf’ [-Wbuiltin-declaration-mismatch]
    5 |     printf("hello, machine\n");
      |     ^~~~~~
tasks/hello.c:5:5: note: include ‘<stdio.h>’ or provide a declaration of ‘printf’

---------------------------

alex@pc:~/c-uefi/m00/topic01$ gcc tasks/hello1.c -o tasks/hello1
/usr/bin/ld: /usr/lib/gcc/x86_64-linux-gnu/13/../../../x86_64-linux-gnu/Scrt1.o: in function `_start':
(.text+0x1b): undefined reference to `main'
collect2: error: ld returned 1 exit status

---------------------------

alex@pc:~/c-uefi/m00/topic01$ gcc tasks/hello2.c -o tasks/hello2
tasks/hello2.c: In function ‘main’:
tasks/hello2.c:7:13: error: expected ‘;’ before ‘}’ token
    7 |     return 0
      |             ^
      |             ;
    8 | }
      | ~            

---------------------------
8ms][main][~/c-uefi/m00/topic01]$ readelf -h build/hello | grep -i 'Entry'
  Entry point address:               0x1060
[7ms][main][~/c-uefi/m00/topic01]$ nm build/hello
000000000000038c r __abi_tag
0000000000004010 B __bss_start
0000000000004010 b completed.0
                 w __cxa_finalize@GLIBC_2.2.5
0000000000004000 D __data_start
0000000000004000 W data_start
0000000000001090 t deregister_tm_clones
0000000000001100 t __do_global_dtors_aux
0000000000003dc0 d __do_global_dtors_aux_fini_array_entry
0000000000004008 D __dso_handle
0000000000003dc8 d _DYNAMIC
0000000000004010 D _edata
0000000000004018 B _end
0000000000001178 T _fini
0000000000001140 t frame_dummy
0000000000003db8 d __frame_dummy_init_array_entry
0000000000002100 r __FRAME_END__
0000000000003fb8 d _GLOBAL_OFFSET_TABLE_
                 w __gmon_start__
0000000000002024 r __GNU_EH_FRAME_HDR
0000000000001000 T _init
0000000000002000 R _IO_stdin_used
                 w _ITM_deregisterTMCloneTable
                 w _ITM_registerTMCloneTable
                 U __libc_start_main@GLIBC_2.34
0000000000001149 T main
                 U puts@GLIBC_2.2.5
00000000000010c0 t register_tm_clones
0000000000001060 T _start
0000000000004010 D __TMC_END__

[17ms][main][~/c-uefi/m00/topic01]$ objdump -d -Mintel --disassemble=T build/hello

build/hello:     file format elf64-x86-64


Disassembly of section .init:

Disassembly of section .plt:

Disassembly of section .plt.got:

Disassembly of section .plt.sec:

Disassembly of section .text:

Disassembly of section .fini:

[70ms][main][~/c-uefi/m00/topic01]$ gdb -q ./build/hello    
Reading symbols from ./build/hello...
(gdb) b main
Breakpoint 1 at 0x1151: file src/hello.c, line 5.
(gdb) r
Starting program: /home/alex/c-uefi/m00/topic01/build/hello 
[Thread debugging using libthread_db enabled]
Using host libthread_db library "/lib/x86_64-linux-gnu/libthread_db.so.1".

Breakpoint 1, main () at src/hello.c:5
5	    printf("hello, machine\n");
(gdb) bt
#0  main () at src/hello.c:5
(gdb) quit
A debugging session is active.

	Inferior 1 [process 33054] will be killed.

Quit anyway? (y or n) y
