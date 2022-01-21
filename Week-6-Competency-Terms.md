**1. Binary/Hexadecimal, Bit, Nibble, Byte, Lossless/Lossy Compression, Metadata**
* Binary: Number system based on only 2 numbers: 0 and 1. It is a base 2 system. 0 represents ‘off’ and 1 represents ‘on’. Each ‘place value’ in a binary number increases by powers of 2. For example, in an 8 bit binary number, you can have 256 possible values. Almost all computer data is represented in binary
[Code](https://drive.google.com/file/d/1DHb-i5SOnUe5-7fMbo4pygejZuFYMErj/view?usp=sharing)
* Bit: A binary digit, smallest unit of data [Binary Math Conversions](https://drive.google.com/file/d/1IuGETH9lhkzflPdq6SybuLkD0II0mGXo/view?usp=sharing)
* Nibble: 4 bits, or half of a byte. Sometimes programmers use half a byte, or a nibble, to store some data and use another nibble for more data, making programming faster.
* Byte: 8 bits, a unit. Can be used to encode a single number, character, or even color
* Lossless: Original data can be perfectly recovered from data compression
Ex: PNG file, where the quality of the original picture is restored
* Lossy: Approximates the original data, reduces the data size. Unnecessary information is removed.
Ex: Typically used in images, video and audio files. JPG is one example



**2. Computer Network, Parallel/Distributed computing**
* Computer Network: interconnected computing devices that can exchange data and share resources with one another
Ex; the internet which connects people around the world
* Parallel Computing: several processors simultaneously execute smaller calculations
Ex: used in computational astrophysics, geoprocessing
* Distributed Computing: linking together multiple computers over a network into a cluster to share data
Ex: telephone networks or the internet

**3. Protocol, TCP/IP, HTTP, GET, POST**
* Protocol: also referred to as a network protocol, it is a set of rules that tells how data is distributed/transmitted between devices that are within the same network
 Examples: wifi, hotspots, ethernet cables 
* TCP/IP: Transmission Control Protocol/Internet Protocol → a set of communication protocols that helps interconnection of devices over the internet, also used as communications protocol in a private computer network
Examples: FTP, Telnet, SNMP
* HTTP: Hypertext Transfer Protocol → application-layer protocol that helps transmit hypermedia documents including HTML → helps with communication that occurs between web browsers/servers 
Examples: baking + investment + e-commerce websites require logging in and prefer secure sites, and so use HTTP 
* GET: requests for data from a web server, some examples being HTML pages or CSS files [Code](https://drive.google.com/file/d/14zgLmnJ5z84iqHdrVGulBasjQ_rdhpSY/view?usp=sharing)
* POST: Data is being delivered to a web browser, such as when a user fills out a form with information or sign up for something [Code](https://drive.google.com/file/d/1qTMQK4RcUnCiitrUGLB4niSofHBZ9tRa/view?usp=sharing)

**4. MVC, CRUD, FETCH, Async, REST, API/Library**
* MVC: Model - View - Controller: a way to organize your code 
* Model: corresponds to all of the data-related logic that the user works with, can either represent the data that can be transferred between View and Controller, function is where we retrieve data.[Code](https://github.com/yolandayangg/n224p4-beans/blob/main/model.py) 
* View: used for all the UI logic of the application, is where we use a form to search the data (HTML/JavaScript).  The Javascript includes a fetch for sending data from User to Backend. 
* Controller: where we set up routes and direct traffic between Model and View.   Receiving request header, formatting response JSON, and handling success/errors are responsibilities of control. [Code](https://docs.google.com/document/d/19wrEG4trIScpAdW-6XuFKkFDgoY2b5njjA-_i8rfPdY/edit) 
* CRUD: Create, Read, Update, Delete [Code](https://docs.google.com/document/d/1aMyoYusyZHzvlLyiOzHrgVBj4JTBdvi5UCu3biGxTCY/edit) 
* Fetch: allow loading information between JavaScript and backend to occur without waiting for result, an asynchronous operation.  Another benefit of fetch and JavaScript is to allow a page update without a page refresh [Code](https://docs.google.com/document/d/1VpbEHz9F5uU7oNBTCHNqiVz3fguOdxMsP8mWgjtyfMY/edit) 
* Async: refers to the occurrence of events independent of the main program flow and ways to deal with such events [Code](https://docs.google.com/document/d/12OW7lOiuZ7pgIdYfdu1Bm4EzCosTIwYtgcgchr1tWF0/edit)
* REST: when you make the database yourself, opposite of a rapid API. (joke and covid API are example of this) 
* API/Library: meaning the functions/methods in a library that you can call to ask it to do things for you - the interface to the library. Those were the developer needs to import or reference a library of code or binary functions before the application can interact with the API [Code](https://docs.google.com/document/d/1KAmytTe4OF_flQCMzpwCOq1ld5DXc9e9oqV8_sAp4TY/edit)

**5. OOP, Class, Attribute, Method, Object**
* OOP (Object-oriented programming): a computer programming model that organizes software design around data rather than logic
class Dog {
   constructor(name, birthday) {
       this.name = name;
       this.birthday = birthday;
   }
 
   //Declare private variables
   _attendance = 0;
 
   getAge() {
       //Getter
       return this.calcAge();
   }
 
   calcAge() {
       //calculate age using today's date and birthday
       return Date.now() - this.birthday;
   }
  
   bark() {
       return console.log("Woof!");
   }
 
   updateAttendance() {
       //add a day to the dog's attendance days at the petsitters
       this._attendance++;
   }
}

* Class: written by a programmer in a defined structure to create an object in OOP. Defines properties common to all objects of one type
* Attribute: a specification that defines a property of an object; refers to set or specific value for a given instance. Generally a property of a property
[Serializable]
public class SampleClass
{
    // Objects of this type can be serialized.
}
The attribute above applies a specific characteristic to a certain class
* Method: part of an object; allows the object to perform an action
L = [1, 2, 3, 4, 5]
L.reverse()
print(L)
This code reversed the list
* Object: integrates code and data; correspond to things in the real world.

**6. Procedures/Functions, Data/procedural Abstraction:**
* Procedures/functions: group of programming instructions; you can use these instructions again and again without having to rewrite the code
def summing_machine(first_number, second_number):
	value = first_number + second_number
	return (value)

answer = summing_machine(5, 7)
print (answer)

print (answer + 1)
* Data/procedural Abstraction: practice of organizing algorithms that could be invoked by name
Ex. sqrt(x) encapsulates the algorithm for calculation the square root of x

**7. Sort, Search-Linear/Binary, Blueprints**
* Sort: puts elements in list of order 
Example: builds array one element at a time by removing one element, finding the correct location, and placing it there
* Linear Search: method to find an element within a list by sequentially checking each element of a list until the match has been found
* Binary Search: algorithm to find item from sorted list of items by dividing half portion of the list to narrow down one location; compares target value to middle element of an array
* Blueprints: high level outline used to develop the software; it is powerful for planning, documenting, and implementing software

Sort example:
int main(){
	
	int size, i , array[21];
	
	printf("Enter total number of elements: ");
	scanf("%d", &size);
	
	printf("Enter %d elements: ", size);
	for(i=0; i < size; i++)
	   scanf("%d", &array[i]);
	   
	//Start sorting the array using the insertion sort algorithm
	insertionSort(size, array);
	
	printf("After Sorting: ");
	for(i=0; i < size; i++)
	   printf(" %d", array[i]);
Linear Search example: 
int search(int arr[], int n, int x)
{
    int i;
    for (i = 0; i < n; i++)
        if (arr[i] == x)
            return i;
    return -1;
}
Binary search example:
int binarySearch(int arr[], int l, int r, int x)
{
    if (r >= l) {
        int mid = l + (r - l) / 2;
 
        // If the element is present at the middle
        // itself
        if (arr[mid] == x)
            return mid;


