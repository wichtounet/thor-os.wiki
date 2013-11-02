The C++ kernel communicate with the assembly micro kernel via interruptions. 

Here are the services provided by the micro kernel: 

* 60: reboot
* 61: register_irq_handler. r8 = irq, r9 = address of the handler
* 62: mmap, return in rax
    * If r8=0, return 1 if failed e820 reading, 0 otherwise
    * If r8=1, return the number of e820 entries
    * If r8=2, return the address where the e820 entries lies