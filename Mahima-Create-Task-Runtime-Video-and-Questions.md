Runtime Video:

https://user-images.githubusercontent.com/89278005/156052527-6e146faf-1c58-48f6-a9f6-0b5f328a8edc.mov

Questions:


3 a. Provide a written response that does all three of the following: Approx. 150 words (for all subparts of 3a combined)

 i. Describes the overall purpose of the program

To provide tailored vacations spots for people of different personalities and ages, since choosing proper vacation spots is essential for people to relax and feel comfortable with the area.


ii. Describes what functionality of the program is demonstrated in the video
The user inputs their personality type (as a letter) and their age, and they click a button to display a list of vacation spots tailored to them.

iii. Describes the input and output of the program demonstrated in the video
Input: The user’s age and personality type (A, B or C).
Output: A list of vacation spots 

3 b. Capture and paste two program code segments you developed during the administration of this task that contain a list (or other collection type) being used to manage complexity in your program. Approx. 200 words (for all subparts of 3b combined, exclusive of program code) 

i. The first program code segment must show how data have been stored in the list. 

vacaylist = ['New York City', 'Tokyo', 'Los Angeles', 'Paris', 'San Diego', 'Hawaii', 'Sedona', 'Amsterdam', 'Seoul'  ]


ii. The second program code segment must show the data in the same list being used, such as creating new data from the existing data or accessing multiple elements in the list, as part of fulfilling the program’s purpose. 

if (self._pt) == "A":
   if (self._age < 30):
       display = (vacaylist[0], vacaylist[2])
   elif (self._age > 30):
       display = (vacaylist[1])
   else:
       display = vacaylist[1]


Then, provide a written response that does all three of the following:

 iii. Identifies the name of the list being used in this response

vacaylist
iv. Describes what the data contained in the list represent in your program
The data represent different vacation spots that the program filters through.

v. Explains how the selected list manages complexity in your program code by explaining why your program code could not be written, or how it would be written differently, if you did not use the list
A list needed to be used because without it, I would have had to write out each vacation spot separately in the program under many conditions, making the program unnecessarily long.

​​3 c. Capture and paste two program code segments you developed during the administration of this task that contain a student-developed procedure that implements an algorithm used in your program and a call to that procedure. Approx. 200 words (for all subparts of 3c combined, exclusive of program code) 

i. The first program code segment must be a student-developed procedure that: □ Defines the procedure’s name and return type (if necessary) □ Contains and uses one or more parameters that have an effect on the functionality of the procedure □ Implements an algorithm that includes sequencing, selection, and iteration 

def __init__(self, pt, age):
   """Built in validation and exception"""

   self._pt = pt
   self._age = 0
   self._display = []
   self._dict = {}
   self._dictID = 0
   # Duration timeElapsed;
   # Instant start = Instant.now();  // time capture -- start
   self.getV()
   # Instant end = Instant.now();    // time capture -- end
   # this.timeElapsed = Duration.between(start, end);

"""Algorithm for building book series list, this id called from __init__"""
def getV(self):
   f = [(random.sample(vacaylist,1))]

   if (self._pt) == "A":
       if (self._age < 30):
           display = (vacaylist[0], vacaylist[2])
       elif (self._age > 30):
           display = (vacaylist[1])
       else:
           display = vacaylist[1]


   elif (self._pt) == "B":
       if (self._age < 30):
           display = (vacaylist[4], vacaylist[5])
       if (self._age > 30):
           display = (vacaylist[3])
       else:
           display = vacaylist[3]

   else:
       if (self._age < 30):
           display = (vacaylist[7], vacaylist[8])
       if (self._age > 30):
           display = (vacaylist[6])
       else:
           display = vacaylist[6]

   self._display = display


ii. The second program code segment must show where your student-developed procedure is being called in your program.

vacay = Vacation("A", 15)
print(f"Here are some book recomendations = {vacay.list}")


Then, provide a written response that does both of the following: 

iii. Describes in general what the identified procedure does and how it contributes to the overall functionality of the program
The program acts as a filter that gives different vacation spots based on the user’s input. It presents different conditionals.

iv. Explains in detailed steps how the algorithm implemented in the identified procedure works. Your explanation must be detailed enough for someone else to recreate it
First, a class called Vacation is created. Then, several objects are created, like self.pt and self.age. Then, the procedure getV is created, where there are 3 conditionals. The first conditional is when the ‘self’ input is A, and the age is greater than 30, two vacation spots in the list are referred to as indexes. An elif statement tells what to display of the age is greater than 30, and if nothing is provided, display the first element in the list. This structure is repeated for the other two personality type conditionals.

3 d. Provide a written response that does all three of the following: Approx. 200 words (for all subparts of 3d combined)

 i. Describes two calls to the procedure identified in written response 3c. Each call must pass a different argument(s) that causes a different segment of code in the algorithm to execute. 

First call: vacay = Vacation("A", 15)
print(f"Here are some vacay recomendations = {vacay.list}")




Second call:
vacay = Vacation ("B", 35)
print(f"Here are some vacay recomendations = {vacay.list}")


ii. Describes what condition(s) is being tested by each call to the procedure 

Condition(s) tested by the first call: If the Personality Type is A, and the age is 15

Condition(s) tested by the second call: If Personality Type is B, and age is 35

iii. Identifies the result of each call 


Result of the first call:  New York City, Los Angeles

​​Result of the second call: Paris
 