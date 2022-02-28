1. Program Code Instructions for input from user List: ordered sequence of elements to represent collection of data Procedure that shares program’s intended purpose Algorithm with sequencing, selection, interaction Calls to procedure Instructions for output based on input 2. Video demonstrating Input to program 1+ aspect of functionality Output by program 3. Written Responses Written Response

 i. Describes the overall purpose of the program

Our program aims to test the math skills of the user by building on their multiplication and division skills. Many students struggle with basic arithmetic and this interactive game is a great platform for them to brush up on their skills before an assessment.

ii. Describes what functionality of the program is demonstrated in the video
The program includes 5 questions that the user then answers.

iii. Describes the input and output of the program demonstrated in the video
The inputs are given for the user to select what problem type between multiplication or division. After they select , there are multiple inputs where they provide the best answer for the question that is written on the screen. The outputs include the math problem that is displayed, results from the user’s response, and the final score based on the number correct or incorrect answers. Code Segments

3 b. Capture and paste two program code segments you developed during the administration of this task that contain a list (or other collection type) being used to manage complexity in your program. Approx. 200 words (for all subparts of 3b combined, exclusive of program code) 
Image https://docs.google.com/document/d/1LAR64R_KJ64VZJdCOH4ntTXyZS3zGnLBBowb2Ox60Rw/edit?usp=sharing

 iii. Identifies the name of the list being used in this response
first_number which stores the first number in the problem and second_number which stores the second number in the program. Both the store values used in the math problems.

Benefits of using list in this program: the lists are useful because they can store all the values in one variable without needing individual variables. The loop also allows for the program to expand without having to repetitively write the same program sequence multiple times. The lists can also be easily inserted or removed without complete reorganization of the structure, unlike an array. Code segments

Procedure that defines procedure’s name and return type 1+ parameters with effect on functionality, algorithm with sequencing, selection, iteration

Describe what procedure does and contribution: the function executed quiz questions and similarly returns the number of correct answers based on the user’s input.

How algorithm works: the function loops through all the values present in the list which creates a problem for the user to solve. The first_number list allows for the first number of the problem to be printed. Then, based on the user’s input of choosing multiplication or division, the multiplication or division operator is printed. After the second_number list prints the next number that the user can use to solve the math problem. If the answer is correct (based on a selection statement) the tracker variable keeps track of the number of correct answers. Once all responses are completed, the function terminates and the number of correct answers is displayed. Written response

 i. Describes two calls to the procedure identified in written response 3c. Each call must pass a different argument(s) that causes a different segment of code in the algorithm to execute. 

ii. Describes what condition(s) is being tested by each call to the procedure 

iii. Identifies the result of each call 
The two calls are M and D; the first being M and the second being D, because D is the else statement. M executes the if statement of the loop, and selects 5 multiplication problems to print out. The selection statement inside the loop will print a problem with the multiply (*) operator. The answer will be calculated by multiplying a value from the first_number list and a value from the second_number list. At the end of the five problems, the program will print the number of answers the user got correct as well as the percentage it corresponds to.

The second call passes the letter D. It essentially works the same as M, but the selection statement will execute the else clause because D is not M. The code will print a divide (/) operator and calculate the answer by dividing a value from the first_number list and a value from the second_number list. At the end of the five problems, the program will print the number of answers the user got correct as well as the percentage it corresponds to.

input: student inputs what they think the answer is. output: correct/incorrect 