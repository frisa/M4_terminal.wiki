# The M4 Terminal application
The application shall be used to load the ELF file to the embedded board. The implemented interface is UART now, which 
will be extended with the Ethernet. This application loads the ELF file parse the file according its content and loads
the .text section to the target. The application was developed and tested on the Linux Mint.

![Parsing the ELF file](https://github.com/frisa/M4_terminal/blob/master/SS_ELF_Parsing.png)

The loading of the program section to the target is done with the following page:

![](https://github.com/frisa/M4_terminal/blob/master/SS_UART_Loading.png)
