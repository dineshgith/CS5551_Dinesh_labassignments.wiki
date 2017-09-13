**Title:** Documentation for Lab Assignment #3

**Name & Class ID:** Dinesh Tirumandyam #39

**Subject:** Create a Mashup Application with UI for searching videos and translating the search keyword.

**Features:** Deployed Google mail Login for the application, YouTube and Yandex Translate API's using a single application.

**Tools Used:** WebStorm-HTML5/CSS/JScript, BootStrap, YouTube_ Data API, Yandex Translate- Language translation API.

**Wire frames:**

_**Login page Wire frame:**_

![](https://github.com/dineshgith/CS5551_Dinesh_labassignments/blob/master/Lab.3/Documentation/Login.wireframe.jpg)

_**Home page Wire frame:**_

![](https://github.com/dineshgith/CS5551_Dinesh_labassignments/blob/master/Lab.3/Documentation/Home.wireframe.jpg)

**Procedure:**

**1. Create Login for the application:**

OAuth 2.0 service provided by Google mail(gmail) is used in the application. This provides flexibility to the User for logging into the application using gmail credentials. Now the user don't need to create separate account and remember the credentials, his/her gmail credentials would work for the application and good part is most portion of the web users will have a Google account.

The login page will have provision to enter the application credentials. The on click Google Sign-in button will redirect user to gmail. See the image below for understanding.

**_Screenshot showing the basic Login page:_**

![](https://github.com/dineshgith/CS5551_Dinesh_labassignments/blob/master/Lab.3/Documentation/Login.JPG)

The user have choice to choose the accounts if already used or try using a different account. See the below image supporting the description.

**_Screenshot showing the gmail authentication:_** 

![](https://github.com/dineshgith/CS5551_Dinesh_labassignments/blob/master/Lab.3/Documentation/gmailaccount.JPG)

![](https://github.com/dineshgith/CS5551_Dinesh_labassignments/blob/master/Lab.3/Documentation/gmailpassword.JPG)

After successful login the user is navigated to the home page.

**2. Home page and operations:**

The Homepage basically is a client side Mashup in our application its a Mashup of two API's i.e, YouTube for displaying the videos and Yandex for translating the keyword to a different language from the default English. The fields and buttons on this page have different functions.

**_Search Field:_** The Home page will have a Search field for giving some keywords as input.

_**Search Button:**_ This On-click search button will display the videos as results for the given keyword. 

_**Display Field:**_ The empty display field will show the given keyword in different language we choose.

_**Drop down selection:**_ The selection menu will Drop all the supported languages by Yandex API.

_**Translate Button**_: The On-click Translate button will display the keyword on Display field in a language that we choose from the Drop down menu.

**_Screenshot showing the Home page:_**

![](https://github.com/dineshgith/CS5551_Dinesh_labassignments/blob/master/Lab.3/Documentation/homepage.JPG)

I used the keyword 'America's got talent' see the video results and the translation output field displaying the same keyword in Hindi. See the attached image below for better understanding.

**_Screenshot showing the operations on Home page:_**

![](https://github.com/dineshgith/CS5551_Dinesh_labassignments/blob/master/Lab.3/Documentation/keywordsearch.JPG)

![](https://github.com/dineshgith/CS5551_Dinesh_labassignments/blob/master/Lab.3/Documentation/translate.JPG)

**Note:** The keyword can be anything that we use on regular YouTube, is supported by the application. The process prescribed by the YouTube and Yandex is followed for generating the API keys to get them work in the application. 

The Source code related files are uploaded to the Source folder and screenshots used in the Documentation are uploaded to the Documentation folders respectively on GitHub.
 
 



 





 