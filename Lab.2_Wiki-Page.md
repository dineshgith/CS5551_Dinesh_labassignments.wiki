

**Title:** Documentation for Lab Assignment #2

**Name & Class ID:** Dinesh Tirumandyam #39 

**Subject:** Create an Application with UI for mapping the location and get Traffic Information.

**Features:** Auto Complete option for searching the Place, Provides information regarding Constructions, Incidents, Congestion, Events.

**Tools Used:** WebStorm-HTML5/CSS/JScript, BootStrap, JSLint, MapQuest- Traffic API, Google- AutoComplete API.

### Application: Traffic Target (make a better way)

**Wire frame Designs:**

_**Main page:**_

![](https://github.com/dineshgith/CS5551_Dinesh_labassignments/blob/master/Lab.2/Documentation/Wireframe_Main.jpg)

_**Login page:**_

![](https://github.com/dineshgith/CS5551_Dinesh_labassignments/blob/master/Lab.2/Documentation/Wireframe_Login.jpg)

_**Register page:**_

![](https://github.com/dineshgith/CS5551_Dinesh_labassignments/blob/master/Lab.2/Documentation/Wireframe_Register.jpg)

_**Home page:**_

![](https://github.com/dineshgith/CS5551_Dinesh_labassignments/blob/master/Lab.2/Documentation/Wireframe_Home.jpg)

**1. Creating a Login screen:**

I used BootStrap for finding some good designs. The login page has provision for typing the Username, Password. It is built with three Highlighting buttons with separate functions. See the image below for the login screen layout.

_Signin-_ For navigating to Home screen

_SigUp-_ For registering as a new User

_Main-_ Navigating back to the Main screen 

_**Screen Shot for Login page:**_

![](https://github.com/dineshgith/CS5551_Dinesh_labassignments/blob/master/Lab.2/Documentation/Loginpage.JPG)

Mouse hover: The page has a special event handling feature for the login container. Initially the container is tilted left on hover it will come straight and the background goes transparent. This is better understood from the image below.

_**Screen Shot for Hover event:**_

![](https://github.com/dineshgith/CS5551_Dinesh_labassignments/blob/master/Lab.2/Documentation/Mousehover.jpg)

**2. Creating the Registration page:** 

The Register page is built with provision to input the data for registering as a new User. The user can submit all the information by On-click Register button. The On-click Login button on the bottom will redirect us to the login page. See the image below showing the layout of the Register page.

_**Screen Shot for Register page:**_

![](https://github.com/dineshgith/CS5551_Dinesh_labassignments/blob/master/Lab.2/Documentation/Register.JPG)

**3. Creating the Home page:**  

It is the core element for the application all the logical operations and functions are performed here. The Home page displays a geographical map and Search box with auto complete feature. I used Google Maps API for getting this worked. This auto complete feature will drop the suggestions as we try to hit some location name in the search box. See the results in the image below when we tried to search 'Charlotte'.

_**Screen Shot for Home page:**_

![](https://github.com/dineshgith/CS5551_Dinesh_labassignments/blob/master/Lab.2/Documentation/Autocomplete.JPG)

Now the Traffic layer JavaScript will take the input as the location name that we searched earlier for finding the traffic results, I used MapQuest Traffic API for working on this layer. This layer also displays small icons/signs for better describing the traffic results in the targeted location. See the image below showing the traffic results in our location(Charlotte).

_**Screen Shot for Traffic layer and results:**_

![](https://github.com/dineshgith/CS5551_Dinesh_labassignments/blob/master/Lab.2/Documentation/trafficlayer.jpg)

**4. Creating the Main page:**

The Main page will highlight the website name 'Traffic Target' and displays the website content like Account- On-click this will navigate to the login page. See the image below for the Main page layout.

_**Screen Shot for Main page:**_

![](https://github.com/dineshgith/CS5551_Dinesh_labassignments/blob/master/Lab.2/Documentation/main.JPG)

**Note:** All the Source code related to each phase of the assignment is uploaded to the Source folder on Git Hub

All the screenshots used in the Documentation are uploaded to the Documentation folder on Git Hub

_**5. Code Quality:**_

Finally the code quality is tested using the JSLint and the reports showing the test results are populated below.

_**Screen Shots showing the test results:**_ 

![](https://github.com/dineshgith/CS5551_Dinesh_labassignments/blob/master/Lab.2/Documentation/JSLint_Main.JPG)
 
![](https://github.com/dineshgith/CS5551_Dinesh_labassignments/blob/master/Lab.2/Documentation/JSLint_LoginStyle.JPG)

![](https://github.com/dineshgith/CS5551_Dinesh_labassignments/blob/master/Lab.2/Documentation/JSLint_Registerpagescript.JPG)

![](https://github.com/dineshgith/CS5551_Dinesh_labassignments/blob/master/Lab.2/Documentation/JSLint_RegisterStyle.JPG)

![](https://github.com/dineshgith/CS5551_Dinesh_labassignments/blob/master/Lab.2/Documentation/JSLint_Home.JPG)

![](https://github.com/dineshgith/CS5551_Dinesh_labassignments/blob/master/Lab.2/Documentation/JSLint_Main.JPG)














