The C++ kernel communicate with the assembly micro kernel via interruptions. 

Here are the services provided by the micro kernel: 

* 60: reboot
* 61: register_irq_handler. r8 = irq, r9 = address of the handler