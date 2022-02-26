Welcome to the AddressBookApplication wiki!


Section A: Description- give a detailed description of how your system works including:

A.1)State of System: a description of what parts are or are not working ---give details. If your system is NOT working and you do not show screenshots of how it is failing and show you have through screen shots tried to insert breakpoints and done debugging you will have points taken off.
For my AddressBook Application, I have most of the expected features of the menu working. I have one small bug in addition where it prints wrong zip code even if the zip code is input correctly. I hope to fix this with office hours help. But overall the code does what it is supposed to achive. This was my first time coding a project in java so it took a notable amount of time and effort to learn syntax. I did have a major setback, I am having many issues to get unit test. I do have some experienced with unit testing in one of my interships, I was provided with examples. I was unsure on how to execute the unit testing on my application and I do take accountabilty for it. 

A.2)List of Classes: with brief desciption of purpose, discuss any data structures/algorithms used their efficiency in relation to the main operations of our menu - loading, addition, removal, find, listing, saving. Use O(n) terminonlogy where n is the number of entries.
I decided to use an array to store and read my data. The data is read in a linear way making the time complexity O(n) in most cases. For Add it is O(1). To remove it is linear O(n), it has to look through every element of the array to find the removal that was selected to remove. Overall it will run in O(n) time. Upon further research, I found a very suitable data structure for this specific application. If we had many more address an arraylist may not be the best possible option. If I had more time or for a next prokect or expansion I wil use a B-Tree the time complexity is O(log n). Which would be more suitbale for larger data sets. 

Section B: JavaDoc URL: Posting of JavaDoc code to your server account. Turn in URL to website. Every class, its variables and methods MUST be documented/described --not just listed.
file:///Users/andrealabraorozco/Desktop/AddressBookJavaDoc/address/data/package-summary.html

Section C: UML/Design: contains the following

C.1) UML Class Hierarchy Diagram: showing Hierarchy and Cardinality and Object Associations for this project.
UML chart from lucid chart link -> https://lucid.app/lucidchart/40905897-e402-4cf1-af73-5d0d58d99425/edit?invitationId=inv_fe7cca30-8fbc-47ef-9403-e4adbd8478fb
<img width="641" alt="Screen Shot 2022-02-25 at 3 11 05 PM" src="https://user-images.githubusercontent.com/65309888/155815238-525ced0d-ac78-4d8a-aa36-9aade69ffc5e.png"> 

Section D: Working Screenshots: screenshots showing your Java Application working (capture screen dumps into a word document) for the following cases:

D.1) Work Instance 1: Read in entries from data file followed by listing. The data file must contain a minimum of 5 addresses. Show output screenshot and also show corresponding contents of data file
<img width="1440" alt="Screen Shot 2022-02-25 at 3 23 57 PM" src="https://user-images.githubusercontent.com/65309888/155816299-907307f7-4565-4b78-a68b-e888733e3821.png">

<img width="1440" alt="Screen Shot 2022-02-25 at 3 24 02 PM" src="https://user-images.githubusercontent.com/65309888/155816308-32fc9690-3a7f-453c-b54b-a5626c00d820.png">


D.2) Work Instance 2: immediately following D.1 do an addition of new AddressEntry object followed by a listing
Show result of a new listing to standard output (i do have a bug here) 
<img width="916" alt="Screen Shot 2022-02-25 at 3 27 52 PM" src="https://user-images.githubusercontent.com/65309888/155816533-acb23323-3d25-4bec-9600-b64ebddccafc.png">


D.3) Work Intsance 3: immediately folllowing D.2 do a removal of a entry followed by a listing 

<img width="926" alt="Screen Shot 2022-02-25 at 3 30 13 PM" src="https://user-images.githubusercontent.com/65309888/155816751-b3bdb06b-a514-4d40-9a97-fadd6e3c0ac3.png">


D.4) Work Instance 4: immediately following D.3 do a find using input that should retrieve at least one entry. Now do a find using input that should retrieve no entries.
Place screenshots of each find here. 

<img width="908" alt="Screen Shot 2022-02-25 at 3 32 49 PM" src="https://user-images.githubusercontent.com/65309888/155816965-df57fec2-4902-4ac7-b4f4-4cfbe5d60574.png">


Section E: Commit Hisotry Screen shots showing the GitHub repository commits, Show Code tree
I had previously created a repository for this assignment when we had exercise due for it and uploaded my first java doc, but I had issues with token access from IntelliJ so I had to create a new repository so it will not show my prior commits 
 
<img width="1440" alt="Screen Shot 2022-02-25 at 3 56 32 PM" src="https://user-images.githubusercontent.com/65309888/155818984-267b2a85-46ba-4142-b075-2b6ea8bb7615.png">

Screenshot of my GitHub with Octotree extension
<img width="1440" alt="Screen Shot 2022-02-25 at 3 55 12 PM" src="https://user-images.githubusercontent.com/65309888/155819029-2e604f20-77ca-4ae3-95c5-7c6c9efafbf8.png">


Section F: Demonstrate Project
Here is the youtube video for my addressBookApplication demo 
https://youtu.be/8nmtLNaTEOk 