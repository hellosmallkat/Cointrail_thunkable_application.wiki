# Contents
The UI and UX for Coin Trail is created and maintained in Thunkable a UI design platform that complies down to React.

1. [Sign Up/In Screen](#sign-up/in-screen)
2. [Profile Screen](#profile-screen)
3. [Expense Screen](#expense-screen)
4. [Trend Screen](#trend-screen)
5. [Subscriptions Screen](#subscriptions-screen)
6. [AI Screen](#ai-screen)
7. [Settings Screen](#settings-screen)
8. [Sign Out Screen](#sign-out-screen)

## Sign Up/In Screen

### Screen
<img src="https://github.com/hellosmallkat/CSC_305_final_project/assets/113190709/9ae36708-8189-4898-a34d-3f204496ef26" width="223" height="385">
<img src="https://github.com/hellosmallkat/CSC_305_final_project/assets/113190709/aa1048be-c6f4-4972-b741-111e21901b15" width="223" height="385">

### Overview

When the sign-in/up screen opens, it first checks for stored credentials. If an email and password are saved, it auto-fills the fields for a quicker login experience. If not, the screen awaits user input. Users can easily toggle between the sign-in and sign-up screens to suit their needs.

During the sign-up process, the code performs validations on the provided email and password. It ensures the email format is correct and that the password meets the strength requirements, including a match between the password and confirmation fields. Upon successful validation, the Firebase sign-up function is called to register a new user account. A message prompts the user to verify their email address to complete the registration. Once verified, the createUser cloud function is triggered to finalize the user creation process. The code is designed to provide helpful error messages, guiding users on how to resolve any issues encountered.

For signing in, the system verifies that both the email and password fields are populated before calling Firebase’s sign-in function to authenticate the user. Post-authentication, the user is directed to their profile screen, marking the completion of the login process.

Note on Security: All password handling is conducted using secure methods, ensuring that user credentials are encrypted and safely managed.

### Code

<img src="https://github.com/hellosmallkat/CSC_305_final_project/assets/113190709/429826b9-3e2f-4c6e-ab0c-9abaf45831a5" width="600" height="150">

## Profile Screen
### Screen
<img src="https://github.com/hellosmallkat/CSC_305_final_project/assets/113190709/ce06141e-b339-4944-b6be-dee4dd603f38" height=400 width=200>
<img src="https://github.com/hellosmallkat/CSC_305_final_project/assets/113190709/ae5ec8fb-71a5-487b-a883-926f1364a3ea" height=400 width=200>

### Overview

This screen works by, when the screen opens a request to the getUser cloud function is made and the returned data is stored in an app variable. A function setUserData is then called to populate the screen fields with the data stored from the database. The code also gives the user the ability to change/add information. One functionality is adding categories to categorize expenses. When a category is added by the user, a request is made to the addCategory and addCategoryTotals functions to update the database after the category has been checked. When the user hits save, the getUserdata function is called again to update the app's data and setUser is called to update the data being displayed.

### Code
<img src="https://github.com/hellosmallkat/CSC_305_final_project/assets/113190709/97d772e0-6392-44dd-80fe-1f673e3d3881" height=150 width=700>

## Expense Screen
### Screen
<img src="https://github.com/hellosmallkat/CSC_305_final_project/assets/113190709/44896574-3a1e-47ed-8566-d2cd08b0fd7c" height=400 width=200>
<img src="https://github.com/hellosmallkat/CSC_305_final_project/assets/113190709/611b576a-a23a-4871-a793-1c8cce6a0fd3" height=400 width=200>

### Overview

This screen works by, when the screen opens a request to the getUser cloud function is made and the returned data is stored in an app variable as a JSON object. This data is then used to populate the screen with properties being taken from the JSON object. The name is taken to display a welcome message to the user as well as the total amount spent is displayed and used to calculate how much of the budget is left. If the user has no money to spend left, a function will display the amount 0 or negative amount in red. The user can also add expenses on this screen and upon verification that an amount, store, and category has been entered correctly, a call to the add expense function is made and a list displaying the expenses is updated.

### Code
<img src="https://github.com/hellosmallkat/CSC_305_final_project/assets/113190709/fe2da8fc-954c-4cfe-a73c-4a7685853bf0" height=200 width=1000>

#### Expense from Pic Code
<img src="https://github.com/hellosmallkat/CSC_305_final_project/assets/113190709/f2329c37-36e1-46fe-8aea-97bc61308c54" height=300 width=600>

This function takes the picture gather from the user and sends the receipt picture to firebase storage so the image can be turned to text which can then be parsed to extract the store, total cost, and ideal category.

## Trend Screen
### Screen
<img src="https://github.com/hellosmallkat/CSC_305_final_project/assets/113190709/651dcf7c-c654-48bc-a712-b1c70bccead5" width="200" height="400">

### Overview

This screen visualizes the amount a user spent in each category and gives the option of displaying the data as a pie chart or bar graph. The pie graph is represented as percentages while the bar and list show the totals spent in each category. The graphs are generated by functions that create a unique API link that populates the specified graph.

### Code
#### Code Overview
<img src="https://github.com/hellosmallkat/CSC_305_final_project/assets/113190709/fff92d46-949e-4811-83d4-9840e091e0aa" width="800" height="400">

#### Pie Chart Code
<img src="https://github.com/hellosmallkat/CSC_305_final_project/assets/113190709/2a44dcc8-3341-44a6-b9d7-467491378f37" width="700" height="1000"> 

This function generates the API URL that is needed to generate a pie chart depicting the user data. It first takes the amount spent in each category and using the total, calculates the percent and writes that to the URL that is storing the base link. Then, based on the number of unique categories, generates a random RGB color, formatting it the the API's specification, and writes that to the URL. Finally, the category names are written to the string as labels.

#### Bar Graph Code
<img src="https://github.com/hellosmallkat/CSC_305_final_project/assets/113190709/57ac1d49-f047-4581-8590-e6db0f42eeae" width="600" height="500">

This function is similar to the Pie Chart function in that it generates the bar chart API link based on the user's date but the format is different. The function starts by setting the API link to the basic URL. The function then takes the category names and writes them to the string as labels first and then traverses the category totals list writing the amounts as the data.

## Subscriptions Screen
### Screen
<img src="https://github.com/hellosmallkat/CSC_305_final_project/assets/113190709/27259667-9ee6-41df-a76e-b49afb050e19" width="200" height="400">
<img src="https://github.com/hellosmallkat/CSC_305_final_project/assets/113190709/4b46aa9b-f468-4598-acb2-81711651d27c" width="200" height="400">

### Overview

This screen works by, when the screen opens a request to the getUser cloud function is made and the returned data is stored in an app variable as a JSON object. This data is then used to populate the screen with properties being taken from the JSON object by calling a setUserData function. These properties are then used to populate a list displaying the store name, cost, and date of payment due. When the code registers the edit button is clicked the group for adding a subscription is made visible. When the code registers save being clicked, it makes sure all fields for adding a subscription are valid and uses the entries to call the addSubscription cloud function to update the database. The getUserData function is called again to update the data being displayed to the user.

### Code
<img src="https://github.com/hellosmallkat/CSC_305_final_project/assets/113190709/3ae6c7f1-e3fb-4612-8f31-d8b6e0cdff8e" width="800" height="220">

## AI Screen
### Screen
<img src="https://github.com/hellosmallkat/CSC_305_final_project/assets/113190709/731ba142-582f-4c15-b021-23be03baf508" width="220" height="385">

### Overview
This screen allows the user to ask AI expense-related questions. This works by when the generate tips button is clicked, the response is sent as the body of the generateTipsAPI URL. This calls a cloud function that makes sure the question is expense-related and sends the response back to the user displayed in the text box.

### Code Overview
<img src="https://github.com/hellosmallkat/CSC_305_final_project/assets/113190709/f0e18565-8207-4966-992d-a04857d4059a" width="1000" height="140">

#### Generate Tip Code
<img src="https://github.com/hellosmallkat/CSC_305_final_project/assets/113190709/30e5e334-7d13-40b4-a8b7-db08929f1a5a" width="588" height="400">

This function takes the question from the user and first makes sure it is not empty before sending an API Post to the generateTip cloud function. The function then gets an appropriate answer before sending it as the response of the post back to thinkable. The response is then shown to the user.

## Settings Screen
### Screen
<img src="https://github.com/hellosmallkat/CSC_305_final_project/assets/113190709/d91139f8-e4c5-474c-b48f-8450a6c87f1c" width="220" height="385">

### Overview
This screen, while not complete, aims to allow the user more customization for a better, more personalized experience. This screen works by storing font style, background color or image, and font color. When a change is made, the field is stored as an app variable and when a different screen loads, it checks these variables to adhere to the settings.

### Code
<img src="https://github.com/hellosmallkat/CSC_305_final_project/assets/113190709/611d763e-f495-4c8b-b13d-deaadfb86ae9" width="1000" height="150">

## Sign Out Screen
### Screen
<img src="https://github.com/hellosmallkat/CSC_305_final_project/assets/113190709/a3510bb1-5f35-4770-b6b7-eec28ada75f8" width="220" height="385">

### Overview

On this screen, when the code recognizes that the NPS score rating button is clicked the code sends an HTTP request to the NPS cloud function with the rating value as the query parameter which saves the rating in the database. When the score is sent, another function is triggered that hides the rating group and makes a message saying thank you for the rating visible. 

If the reset password button is clicked, the Firebase reset password function is triggered allowing the user to reset the password through their session email. 

If the sign-out button is clicked, the Firebase Sign-out function runs taking the user back to the login screen and ending the session.

### Code
<img src="https://github.com/hellosmallkat/CSC_305_final_project/assets/113190709/75cdff1c-2508-4aed-a5d0-1affd65c4c11" width="750" height="100">