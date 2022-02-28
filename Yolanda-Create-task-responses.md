A.
The purpose of this program is to test basic math problems in multiplication and division and report the percent correct back to the user. The video demonstrates both the multiplication and division quizzes where the user is asked for the problem type and then given 5 problems, each with a chance to answer and the results reported back.

The video demonstrates 2 different inputs and 3 different outputs. The inputs demonstrated are asking users to select a problem type and then providing a guess for the problems. The three outputs demonstrated are outputting the problem, outputting the results from each guess, and outputting the final score at the end.

B.
Capture and paste two program code segments you developed during the administration of this task that contain a list (or other collection type) being used to manage complexity in your program.
First code segment:

first_number = [8, 12, 6, 20, 10]
second_number = [2, 3, 3, 4, 5]
Second code segment:

print(first_number[i], end = " "),
if (type == "M"):
    print("*", end=" "),
    correct = first_number[i] * second_number[i]
else:
    print("/", end = " "),
    correct = first_number[i] / second_number[i]
print(second_number[i])
The program uses two lists, first_number and second_number. Each list stores the values that are used in the math problems. first_number stores the first number in the problem and second_number stores the second number, which is the divisor for division problems.

The lists manages complexity in two different ways. First, by using the lists instead of individual variables, the list can store all the values in one variable and use a loop to create the problem. This also allows the program to expand easily by setting the loop length to the length of the lists. Without list, the program would have to use individual variables and written sequentially instead of with a loop.

Additionally, by storing the specific values for the problem it allows for the program to create division problems that result in integer answers. If the program generated random numbers, it would be much more complex to create problems that would result in integer answers.

C.

Capture and paste two program code segments you developed during the administration of this task that contain a student-developed procedure that implements an algorithm used in your program and a call to that procedure.

First code segment:

def calculate(type):
    score = 0
    for i in range(num_problems):
        print(first_number[i], end = " "),
        if (type == "M"):
            print("*", end=" "),
            correct = first_number[i] * second_number[i]
        else:
            print("/", end = " "),
            correct = first_number[i] / second_number[i]
        print(second_number[i])
        answer = int(input("Enter your answer:"))
        if answer == correct:
            print("Correct!")
            score += 1
        else:
            print("Good try!")
        print()
    return score


Second code segment:

score = calculate(type) * 100 / num_problems

The selected function contributes to the overall execution of the program by executing the quiz questions and returning how many questions were correct. The function takes the type of questions as an input and then returning the number of correct answers back to the main program.

The function does this by looping through all the values in the list to create a problem. Inside the loop, the function starts by printing out the first number of the problem from the first_number list. It then uses a selection statement to print out the operator and calculate the correct answer for either a division or multiplication problem based on the passes parameter. Next, it prints out the second number from the second_number list and asks the user for their guess. Using a selection statement, it compares the correct answer to the user's input and reports out the results. If the answer is correct, it also adds to a tracker variable that keeps track of the number of correct answers. At the end of the loop, the function terminates by returning the number of correct answers.

D.

The two test cases are based on passing a different input to create different types of problem in the function (multiplication versus division). The first call will pass the letter M. Based on this call, the program should select a multiplication problems to print out. Inside the loop, the selection statement will execute the first part of the selection statement and print a problem with a * operator. It will also calculate the answer by multiplying the values from the first_number and second_number lists. The result of the call will be to print 5 multiplication problems and return the number of correct answers.

The second call will pass the letter D. Based on this call, the program should select a multiplication problem. Inside the loop, the selection statement will execute the else clause since D does not equal M. As a result, the code will print a / operator and calculate the answer by dividing the first_number value by the second_number value. The result of the call will be to 

https://user-images.githubusercontent.com/89219568/156053478-a5146ec9-eea9-49b6-91ba-9698b75f8fbb.mp4

print 5 division problems and return the number of correct answers.