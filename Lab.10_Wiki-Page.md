**Application:** Create a REST service and deploy on Smart watch emulator, Create a NodeJS mash up application to deploy on Heroku.

**Task:** Documentation for Lab Assignment #10

**Subject:** Edamam API for Diet tracking in Smart watch, A mash up of Edamam's & Knowledge search API for deploying on Heroku.

**Features:** Application Compatibility with Web, Results on single screen, Deployed in Heroku cloud platform, URL to Access from any network.

**Tools Used:** Webstorm, Android studio, Heroku cloud platform.

**Procedure:**

**a. Smart watch:**

1. Initially when the applications starts it will a screen for inputting the search item i.e, the favorite food item for the user.

  _**Screenshot:**_ Initial screen

![](https://github.com/dineshgith/CS5551_Dinesh_labassignments/blob/master/Lab.10/Documentation/enter.JPG)

2. When the field is filled with some content it shows suggestions for the user search and makes it a flexible search with no typos.

  _**Screenshot:**_ Search field and content

![](https://github.com/dineshgith/CS5551_Dinesh_labassignments/blob/master/Lab.10/Documentation/contentfield.JPG)   

3. After a successful attempt applications takes user to the main screen with the user input already searched and a submit button for displaying the description for the food product. This can be better understood from the screenshots below.

  _**Screen shot:**_ Application Main screen

![](https://github.com/dineshgith/CS5551_Dinesh_labassignments/blob/master/Lab.10/Documentation/main.JPG)

  _**Screen shot:**_ Attempt with the  search results

![](https://github.com/dineshgith/CS5551_Dinesh_labassignments/blob/master/Lab.10/Documentation/display.JPG)

**b. Mash Up application and Heroku deployment:**

1. For the mash up application the Home screen has a search field and a on-click submit button for pushing the user request to the rest service.

  _**Screen shot:**_ Home Page

![](https://github.com/dineshgith/CS5551_Dinesh_labassignments/blob/master/Lab.10/Documentation/homelocal.JPG)

2. The search results of the Edmam's api- for Calories and Quantity of the food product. Knowledge search api- for description of the food product. The mashed up results are generated as a list and displayed.

  _**Screen shot:**_ Search results
![](https://github.com/dineshgith/CS5551_Dinesh_labassignments/blob/master/Lab.10/Documentation/homelocal.JPG)

3. For deploying the application on Heroku the project is built locally and pushed to the Heroku git for generating the url and giving user permissions. See the below screen shots for the procedure and commands used for deploying the application.

  _**Screen shot:**_  git init, git add, heroku login

![](https://github.com/dineshgith/CS5551_Dinesh_labassignments/blob/master/Lab.10/Documentation/Termi1.JPG)

  _**Screen shot:**_ 

![](https://github.com/dineshgith/CS5551_Dinesh_labassignments/blob/master/Lab.10/Documentation/termi2.JPG)

  _**Screen shot:**_ (generated url). git master

![](https://github.com/dineshgith/CS5551_Dinesh_labassignments/blob/master/Lab.10/Documentation/termi3.JPG)

  _**Screen shot:**_ 

![](https://github.com/dineshgith/CS5551_Dinesh_labassignments/blob/master/Lab.10/Documentation/termi4.JPG)

  _**Screen shot:**_ 

![](https://github.com/dineshgith/CS5551_Dinesh_labassignments/blob/master/Lab.10/Documentation/termi5.JPG)

4. **Application URL:** https://foodanddiet.herokuapp.com

**Note:** The Source code related files are uploaded to the Source folder, screenshots used in the Documentation are uploaded to the Documentation folders respectively on GitHub.