Theme: overall earth tones with interactive elements that attracts a users attention 

_Everything needs to be extended to layouts so that this theme is consistent everywhere. Once extended, feel free to add anything to make the page nice. Guidelines are below. DNHS WHA template will be used_

Static/assets: 
* all pictures are kept here 
* try keeping all pictures svg, but if png is fits better for the page, we will go for that 

templates/layouts: this is where all the main pages associated with are project idea will be located 
* Quiz page: answers are not consider red right or wrong, rather correlated to personality A, B, C, D
* An individual information page that talks about each personality type --> when quiz results come out, it should pop-up immediately
* Grayscale images --> put images associated with each personality type
* Use buttons that toggle between colors when you click on them
* A "friend request" to connect with those of same personality type
* A game to test knowledge of personality types in general -->  like a jeopardy, should be interactive and let the users gain more knowledge
* Each information page should have a random facts generator that displays personalized things like study methods, clothes to wear, etc. based on results for each personality type 
* Log-in page --> we need a database to store this information --> have done so by saving sign-ups in a google spreadsheet, but this isn't the best way to do that
* Includes navbar incorporated a search bar

templates/aboutme
* Create an html file and name it to your name for your about me page (each scrum team member should have a file with their own name) 
* Extend to layouts! This should be the first step taken 
* Follow Nayana's template for general formatting. No strict requirements because About Me pages should be customized to members' tastes, but the following should be kept in mind: 
   * Put everything in {% block content %} but use comments to separate different sections of the page (such as the pictures, toggle, links to 
     journals)  
   * Boot strap is used to create a layout with three pictures. The use of this is optional, but it adds a more aesthetic and organized layout to your 
     page 
   * Always use earth tone colors. These include green, brown, and white
   * Font should be gilroy serif --> size depends based one whether it is a heading or content 
   * A link or button can be used to direct to journal pages





templates/minilabs: this is where all the class assignments go, no specific theme necessary, but please extend to base for consistency 

templates/personal: this is where the about me pages go 
* Random fact generator about yourself
* Create a toggle between two different images of yourself


Additional elements: 
* node_modules will be used to create a SCSS file that will make uniformal changes throughout the website