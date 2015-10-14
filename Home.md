# Simple Assembler Simulator Wiki 
This simple software aims to provide a testbed to try Assembly programs for the "Elementi di Informatica e Programmazione" course.
## How to install
The simplest way is to download the correct binary (for Windows, Linux or MacOsX) from [this page](https://github.com/alessandro-bugatti/simple_assembler_simulator/releases).   
If you prefer to compile from source code you can clone this repository and then using your favourite C++ compiler to create the executable. 
## How to compile
There is a Code::Blocks project inside the main folder, so, if you have this IDE installed, it should be very simple to open it and compile it.  
There is also an Xcode project for Apple computers, it should work, but I have never tried to compile it by myself (I'm not a proud owner of an Apple computer...).  
Finally if you prefer to compile using the command line the command is:

    g++ -O2 -std=c++11 -o simple_assembler_simulator main.cpp ./src/*.cpp -I ./include

## How it works
It works in the same way with both Windows, Linux and MacOsX.  
Open a shell inside the folder where the binary is, then it is possibile to start an Assembly file through a command line argument, e.g.

    simple_assembler_simulator test.asm

or without any arguments. In this case the program will ask you the name of the file to load.  
In the menu there are three choices (at the moment):
* **Run**: the programm will run all at once without any feedback 
* **Show registers**: the program will prompt you to insert which registers you want to see. For example to see the registers from R1 to R4 you have to insert 1 in _From:_ field and 4 in _To:_ field.    
A typical output could be the following:
<pre>
    Register |  Value(hex) |  Value(dec) |
------------------------------------------
          R1 |       0x3e8 |        1000 |
          R2 |       0x3e6 |         998 |
          R3 |       0x76c |        1900 |
          R4 |       0x1c2 |         450 |
</pre>
where in the first column there is the register's name, then in the others two columns there are the values in both hexadecimal and decimal format.
* **Show memory**: the programm will prompt you to insert which memory area will have to show. As for the registers, insert the initial and final address of the memory area to display. It is possible to insert the addresses both in hexadecimal or in decimal format.    
A typical output could be the following:
<pre>
   Addr(hex) |   Addr(dec) |  Value(hex) |  Value(dec) |
--------------------------------------------------------
        0x64 |         100 |         0x1 |           1 |
        0x65 |         101 |           0 |           0 |
        0x66 |         102 |         0x2 |           2 |
        0x67 |         103 |           0 |           0 |
        0x68 |         104 |         0x3 |           3 |
        0x69 |         105 |           0 |           0 |
        0x6a |         106 |         0x4 |           4 |
        0x6b |         107 |           0 |           0 |
        0x6c |         108 |         0x5 |           5 |
        0x6d |         109 |           0 |           0 |
        0x6e |         110 |         0x6 |           6 |
</pre>
where the first two columns contain the addresses as hexadecimal and decimal numbers and the following ones the value related to them. Because every cell in the memory is 8 bit long, if a 16 bit value is stored in memory it will show as composed of its high and low part. 

