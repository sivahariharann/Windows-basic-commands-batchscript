# Windows-basic-commands-batchscript
Ex08-Windows-basic-commands-batchscript

# AIM:
To execute Windows basic commands and batch scripting

# DESIGN STEPS:

### Step 1:

Navigate to any Windows environment installed on the system or installed inside a virtual environment like virtual box/vmware 

### Step 2:

Write the Windows commands / batch file . Save each script in a file with a .bat extension. Ensure you have the necessary permissions to perform the operations. Adapt paths as needed based on your system configuration.
### Step 3:

Execute the necessary commands/batch file for the desired output. 




# WINDOWS COMMANDS:
## Exercise 1: Basic Directory and File Operations
Create a directory named "my-folder"

## COMMAND AND OUTPUT

Remove the directory "my-folder"
<img width="353" height="92" alt="image" src="https://github.com/user-attachments/assets/897727c8-57c4-4e28-be94-66ce93ef1dd5" />


## COMMAND AND OUTPUT


Create the file Rose.txt

<img width="306" height="80" alt="image" src="https://github.com/user-attachments/assets/9f1edf5e-2926-4bd6-a605-be62b232b60c" />


## COMMAND AND OUTPUT


Create the file hello.txt using echo and redirection

<img width="367" height="101" alt="image" src="https://github.com/user-attachments/assets/00465486-4e6c-4479-96a0-1571c249eb72" />

## COMMAND AND OUTPUT

Copy the file hello.txt into the file hello1.txt

<img width="453" height="92" alt="image" src="https://github.com/user-attachments/assets/d440d7c3-dbc5-46e3-bd87-0ac337d482ef" />

## COMMAND AND OUTPUT

Remove the file hello1.txt
<img width="459" height="104" alt="image" src="https://github.com/user-attachments/assets/881b74dc-2000-4281-8f03-2a0a310711e8" />


## COMMAND AND OUTPUT

List out the file hello1.txt in the current directory
<img width="459" height="104" alt="image" src="https://github.com/user-attachments/assets/60be2303-318f-4209-9a25-0b5114e8ac0b" />


## COMMAND AND OUTPUT

List out all the associated file extensions 

<img width="430" height="188" alt="image" src="https://github.com/user-attachments/assets/42e18d4d-1391-44d0-92f4-cefaa9d7b508" />

## COMMAND AND OUTPUT


Compare the file hello.txt and rose.txt
<img width="392" height="221" alt="image" src="https://github.com/user-attachments/assets/07a7a00f-94bd-48a6-a85f-d55775a2759c" />
## COMMAND AND OUTPUT

## Exercise 2: Advanced Batch Scripting
Create a batch file named on the desktop. The batch file need to have a variable assigned with a desired name for ex. name="John" and display as "Hello, John".





## OUTPUT



Create a batch file  on the desktop that checks whether a user-input number is odd or not. The script should:
Prompt the user to enter a number.
Calculate the remainder when the number is divided by 2.
Display whether the number is odd or not.
Ask the user if they want to check another number.
Repeat the process if the user enters Y, and exit with a thank-you message if the user enters N.
Handle invalid inputs for the continuation prompt (Y/N) gracefully.

<img width="389" height="134" alt="image" src="https://github.com/user-attachments/assets/ff90c00c-d7b6-4e18-97f7-4fef5df9ced1" />

## OUTPUT




Write a batch file that uses a FOR loop to iterate over a sequence of numbers (1 to 5) and displays each number with the label Number:. The output should pause at the end.


<img width="469" height="202" alt="image" src="https://github.com/user-attachments/assets/f06c1413-8d98-48b9-bc53-b741674c22c7" />


## OUTPUT


<img width="358" height="158" alt="image" src="https://github.com/user-attachments/assets/ec4b61a9-3b03-4760-b8ec-6f915c5a6a0b" />

Write a batch script to check whether a file named sample.txt exists in the current directory. If the file exists, display the message sample.txt exists. Otherwise, display sample.txt does not exist. Pause the script at the end to view the result.

Instructions:
Use the IF EXIST conditional statement.
Make sure the script works for files located in the same directory as the batch file.
Use pause to keep the command window open after displaying the message.
Expected Output (if the file exists):

## OUTPUT

<img width="394" height="89" alt="image" src="https://github.com/user-attachments/assets/bc1ee5fa-3a06-4c1b-b26e-9525cf06b996" />
Write a batch script that displays a simple menu with three options:
Say Hello – Displays the message Hello, World!
Create a File – Creates a file named newfile.txt with the content This is a new file
Exit – Exits the script with a goodbye message
The script should repeatedly display the menu until the user chooses to exit. Use goto statements to handle menu navigation.


## OUTPUT



# RESULT:
The commands/batch files are executed successfully.

