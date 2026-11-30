File	Description
process_creation.c	Creates a child process using fork() and displays the parent and child process IDs.
file1.c	Defines the hello() function. In the final version used here, it prints Maryamyasser.
file2.c	Contains main() and calls the hello() function defined in file1.c.
simple_program.c	A small program that prints a message to the terminal.
Makefile	Contains the commands needed to compile the three programs using make.
answer.txt	Explains the purpose of each C file and the Makefile.


How to Compile and Run
Open the terminal in the project folder.
1. Build the programs
make process_creation output_program simple_program
2. Run the programs
./process_creation
./output_program
./simple_program
The process IDs shown by process_creation will be different each time the program runs.
Background Process Commands
Start a process in the background:
sleep 300 &
List background jobs:
jobs
Find the process ID:
ps aux | grep sleep
Stop a process:
kill PID
Pause and resume a process:
kill -STOP PID
kill -CONT PID
Replace PID with the actual process ID.
Linker and Loader
The command below compiles file1.c and file2.c together and creates one executable file:
gcc file1.c file2.c -o output_program
To compile the simple program and inspect its dynamic library dependencies:
gcc simple_program.c -o simple_program
ldd simple_program
ldd displays the shared libraries required by the executable.
Notes
- Run the commands from the directory that contains the source files and the Makefile.
- The output of fork() can appear in a different order depending on how the operating system schedules the two processes.
- The PID values and memory addresses shown by Linux tools are expected to change between runs.
