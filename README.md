# Project: `doing_ls` Script with Output Redirection

## Overview
This mini-project demonstrates how to create a simple executable script in Linux, run it, and redirect its output to a file using standard output redirection.

## Steps Performed

1. **Create the script file**  
   A new file named `doing_ls` was created containing the single command:
   ```bash
   ls```

2. **Make the script executable**
   The file's permissions were updated to allow execution:
   ```bash
   chmod +x doing_ls```

3. **Run the script with output redirection**
   The script was executed, and its standard output (stdout) was redirected
   into a file named file1 in the same directory:
   ```bash
./doing_ls > file1```
`./doing_ls` runs the script.
`>` redirects *stdout* (file descriptor 1) from the terminal to `file1`.

## Concept Demonstrated
This project illustrates **standard output redirection** in Linux:

> `>` sends normal output to a file instead of displaying it on the terminal.

Only **stdout** is redirected;
error messages (**stderr**) would still appear on the terminal
unless explicitly redirected using `2>`.


If file1 exists, it is overwritten; if not, it is created.
