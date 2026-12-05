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

<img width="431" height="57" alt="image" src="https://github.com/user-attachments/assets/5fd56f76-47e6-46d6-9e6d-9324bec25bfd" />

Remove the directory "my-folder"

## COMMAND AND OUTPUT

<img width="427" height="57" alt="image" src="https://github.com/user-attachments/assets/49d5e117-9b4c-4b11-98eb-4d822746bff5" />


Create the file Rose.txt

## COMMAND AND OUTPUT

<img width="587" height="290" alt="image" src="https://github.com/user-attachments/assets/e628f87f-c943-40ab-9c26-9d42131a122e" />


Create the file hello.txt using echo and redirection

## COMMAND AND OUTPUT

<img width="447" height="121" alt="image" src="https://github.com/user-attachments/assets/942919b1-a21f-49a7-ab44-4f670f4853a1" />

Copy the file hello.txt into the file hello1.txt
## COMMAND AND OUTPUT

<img width="640" height="147" alt="image" src="https://github.com/user-attachments/assets/8313621f-7a00-4841-b204-645b61bd3c90" />

Remove the file hello1.txt

## COMMAND AND OUTPUT

<img width="625" height="230" alt="image" src="https://github.com/user-attachments/assets/0b5e0097-c377-4d46-a3b2-1c4a15fe04e4" />

List out the file hello1.txt in the current directory

## COMMAND AND OUTPUT

<img width="663" height="555" alt="image" src="https://github.com/user-attachments/assets/33897d02-e95b-4cdf-8042-7aa0e6798105" />

List out all the associated file extensions 

## COMMAND AND OUTPUT

<img width="680" height="227" alt="image" src="https://github.com/user-attachments/assets/43b0ed00-8b70-4df3-928b-82bdab87e307" />

Compare the file hello.txt and rose.txt

## COMMAND AND OUTPUT

<img width="643" height="211" alt="image" src="https://github.com/user-attachments/assets/b37ea82c-e078-4e97-9fa2-900e900b28d0" />

## Exercise 2: Advanced Batch Scripting
Create a batch file named on the desktop. The batch file need to have a variable assigned with a desired name for ex. name="John" and display as "Hello, John".


## OUTPUT

<img width="528" height="173" alt="image" src="https://github.com/user-attachments/assets/60e5ee67-864b-4053-ab4f-9eb44d378ca2" />


Create a batch file  on the desktop that checks whether a user-input number is odd or not. The script should:
Prompt the user to enter a number.
Calculate the remainder when the number is divided by 2.
Display whether the number is odd or not.
Ask the user if they want to check another number.
Repeat the process if the user enters Y, and exit with a thank-you message if the user enters N.
Handle invalid inputs for the continuation prompt (Y/N) gracefully.



## OUTPUT

<img width="797" height="338" alt="image" src="https://github.com/user-attachments/assets/0593f29b-b69a-42a7-b17d-ec338deae001" />


Write a batch file that uses a FOR loop to iterate over a sequence of numbers (1 to 5) and displays each number with the label Number:. The output should pause at the end.


## OUTPUT

<img width="607" height="225" alt="image" src="https://github.com/user-attachments/assets/306131dc-8423-4fe9-b93d-19d6aec82018" />


Write a batch script to check whether a file named sample.txt exists in the current directory. If the file exists, display the message sample.txt exists. Otherwise, display sample.txt does not exist. Pause the script at the end to view the result.

Instructions:
Use the IF EXIST conditional statement.
Make sure the script works for files located in the same directory as the batch file.
Use pause to keep the command window open after displaying the message.
Expected Output (if the file exists):

## OUTPUT

<img width="636" height="322" alt="image" src="https://github.com/user-attachments/assets/0e24ed38-f033-4cf1-8086-2e2cee9d81fe" />

Write a batch script that displays a simple menu with three options:
Say Hello – Displays the message Hello, World!
Create a File – Creates a file named newfile.txt with the content This is a new file
Exit – Exits the script with a goodbye message
The script should repeatedly display the menu until the user chooses to exit. Use goto statements to handle menu navigation.


## OUTPUT

<img width="620" height="472" alt="image" src="https://github.com/user-attachments/assets/8ede8ead-cc83-4538-97a8-4ae99fccfbfa" />

# RESULT:
The commands/batch files are executed successfully.

