# Kitchen Vesta

### Document Revision History

- Rev. 1.0 2021-10-30 - Initial version


# System Architecture

![User Architecture.png](https://user-images.githubusercontent.com/56293671/139517626-cc046a92-ff21-4b53-82b8-227b9d08a228.png)

- Frontend
    - React: Javascript Library
    - Redux: Javascript Library
    - Material-UI: React UI Library
- Backend
    - Django: Python Framework
    - MySQL: Database management system based one SQL
- User sends Http request through Frontend → Frontend sends Json request to Backend → Django communicates with Database and do the requested job → Django sends Json response to Frontend → User receives Http response from Frontend

---

# Design Details

## **Backend**

### Model ER Diagram

## Frontend

### UI Requirements

[https://viewer.diagrams.net/?border=0&tags=%7B%7D&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Frontend_UML.drawio&open=Uhttps%3A%2F%2Fraw.githubusercontent.com%2Fswsnu%2Fswpp2021-team5%2Fmain%2Fdiagrams%2FFrontend_UML.drawio](https://viewer.diagrams.net/?border=0&tags=%7B%7D&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Frontend_UML.drawio&open=Uhttps%3A%2F%2Fraw.githubusercontent.com%2Fswsnu%2Fswpp2021-team5%2Fmain%2Fdiagrams%2FFrontend_UML.drawio)

### Frontend Components

**Pages**

[https://viewer.diagrams.net/?border=0&tags=%7B%7D&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Page%20Diagram.drawio&open=Uhttps%3A%2F%2Fraw.githubusercontent.com%2Fswsnu%2Fswpp2021-team5%2Fmain%2Fdiagrams%2FPage%2520Diagram.drawio](https://viewer.diagrams.net/?border=0&tags=%7B%7D&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Page%20Diagram.drawio&open=Uhttps%3A%2F%2Fraw.githubusercontent.com%2Fswsnu%2Fswpp2021-team5%2Fmain%2Fdiagrams%2FPage%2520Diagram.drawio)

**Components**

[https://viewer.diagrams.net/?border=0&tags=%7B%7D&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Component%20Diagram.drawio&open=Uhttps%3A%2F%2Fraw.githubusercontent.com%2Fswsnu%2Fswpp2021-team5%2Fmain%2Fdiagrams%2FComponent%2520Diagram.drawio](https://viewer.diagrams.net/?border=0&tags=%7B%7D&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Component%20Diagram.drawio&open=Uhttps%3A%2F%2Fraw.githubusercontent.com%2Fswsnu%2Fswpp2021-team5%2Fmain%2Fdiagrams%2FComponent%2520Diagram.drawio)

- StatsWeekly
    - should be given the user's nutrition/calorie info of the week from the <Nutrition Analysis> Container by props
- StatsMonthly
    - it shows visual statistics by sub-component(?) <SpecificMonth> so that the user can select the month of the past to check out
    - !? : 한달치 영양정보를 props로 받을지, 컴포넌트가 직접 DB에 접근할지 결정해야 함.
- SpecificMonth
    - it should be given the nutrition/calorie records of the selected month from <StatsMonthly> by props

## Backend

### Model ER-Diagram

![Backend er diagram](https://user-images.githubusercontent.com/56293671/139517745-d807824e-efc0-4c94-8da1-932871e6a11d.png)

[Backend API](https://www.notion.so/66d6164f22b54711a69339855fb59180)

## Frontend Description

### **Page**

*[Authorization related]*

### Login Page (/login)

- Let a user login with username and password.
- With valid username and password, the user will be redirected to the `Main` page after pressing the `submit-button`.
- If the user clicks the `signup-button`, redirect to the SignUp Page.

### **Main Page (/main)**

- Shows recommendation for the next meal.
- Shows the user's nutritional information for the past day and week.
- Allows the user to check their previous meals.
- If the user didn't eat anything for the specific meal, they click the `skip-button` .
- If the user clicks `not-followed-recommendation-button`, they are redirected to `Food Record (/record)`.
- If the user clicks `followed-recommendation-button`, they are redirected to `Food Record (/record)`**.**
- If the user clicks `record-snack-button`, they are redirected to `Food Record (/record)`.
- If the user clicks `past-meal-record-button`, they are redirected to `Past Meal Record (/history)`**.**
- If the user clicks `menu-recommendation-button`, they are redirected to `Menu Recommendation (/recommendation)`**.**
- If the user clicks `nutrition-analysis-button`, they are redirected to `Nutrition Analysis (/statistics)`**.**
- If the user clicks `setting-button`, they are redirected to `Setting (/setting)`**.**
- If the user clicks `nutrition-recipe-button` for the recommended meal, they are redirected to `Nutritional Info and Recipe (/recipe)`

*[Record related]*

### Past Meal Record Page (/history)

- Show all previous `<Record/>` in a single list `<Records/>`. The picture of each record will be shown in a list.
- If the user clicks a `previous-meal-detail-button` in a single record, the user will be redirected to `Previous meal` page.
- If the user clicks a `logout-button`, the user will be logged out then redirected to the `/login` page.
- If the user clicks a `food-record-button`, the user will be redirected to `/record` page.
- Components included: `<Records/>`, `<Record/>`

### Previous Meal (/history/:id)

- Show detailed informations of the selectedRecord of the `:id`.
- Show the image of the meal and the nutritional information, and the date information.
- If the user clicks a `back-to-records-button`, the user will be redirected to the `/history` page.

### **Food Record (/record)**

- Allows the user to upload a photo of their meal and view the photo they uploaded.
- If the user clicks `upload-photo-button` after uploading a photo, they are redirected to `Confirm Detection (/confirm)`**.**
- If the user clicks `main-page-button`, they are redirected to `Main Page (/main)`.

### **Confirm Detection (/confirm)**

- Displays the image the user uploaded in the `Food Record Page (/record)` ****along with the type of foods in the image and the meal's total calorie, carbs, proteins, and fat. This information is first generated by the service by inspecting the meal image.
- If the detection result(food type, calories, etc) is correct, the user clicks 'confirm-button'. Then this meal is added to `<Record/>` and the user is redirected to `Create Review (/review/:id)`.
- If the detection result is wrong, the user clicks 'edit-result-button'. The user then inputs the correct food name and the meal is added to `<Record/>`**.** The user is then redirected to ****`Create Review (/review/:id)`**.**
- If the user clicks 'main-page-button', they are redirected to `Main Page (/main)`**.**

### **Create Review (review/:id)**

- write something

*[Recommendation Related]*

### **Menu Recommendation (/recommendation)**

- Show meal recommendation for today, including Breakfast, Lunch and Dinner
- If the user clicks `other-meal-breakfast-button`, the user can see other recommendation for breakfast
- If the user clicks `other-meal-lunch-button`, the user can see other recommendation for lunch
- If the user clicks `other-meal-dinner-button`, the user can see other recommendation for dinner
- If the user clicks `nutrition-recipe-button` for each recommended meal, it will be redirected to Nutritional Info and Recipe page (`/recipe`)
- If the user clicks `main-page-button`, it will be redirected to Main Page (`/main`)

*[Meal Nutrition and Recipe Related]*

### **Nutritional Info and Recipe (/recommendation/:id)**

- Show nutritional information and recipe for the meal with `:id`
- If the user clicks `meal-recommendation-button`, it will be redirected to Meal Recommendation page (`/recommendation`)

### Sign up **(/signup)**

1. user can create a new account at this page
2. by filling up user name input(?) & password input  and then hitting register button, the user's new account is created
3. the user can check if the user name he entered already exist 
4. if the user's registration is accepted, he/she is redirect to setting page(/setting)
5. if the user clicks login-page-button, he/she is redirected to Login page(/login) 

### Setting (/**setting**)

1. registered user can set all his/her required information at this page
2. this page shows his/her information that was set before
3. if the user has never set his/her information, the value of each is 'undefined'
4. the user can set his/her sex, age, height, weight
5. the user can set his/her daily goal of calorie
6. the user can set the food he/she can't eat
7. if the user clicks confirm button after setting or editing his/her information, the page is reloaded and the changes are saved
8. if the user clicks main page(/main) button, he/she is redirected to main page

### Nutrition Analysis (/statistics)

1. at this page the user can check out his/her nutritional records daily/weekly/monthly
2. also, the user can check the calorie he/she ate at the day, with the target calorie he/she set
3. when the user is located in this page, it pop-up the notification which advise him/her on nutrient management
4. when the user clicks one of the 'daily'/'weekly'/'monthly' button, the nutrition/calorie statistics on selected period is displayed with visual graph. **In default**, this page shows the statistics on daily intake. 
5. the user also can see any analysis of the past month by clicking related button 
6. if the user clicks main page(/main) button, he/she is redirected to main page

### States of Reducer
| Reducer | State            | Description                                                                                              |
|---------|------------------|----------------------------------------------------------------------------------------------------------|
| User    | user             | contains user information                                                                                |
|         | currentUser      | selected user information                                                                                |
| Records | userRecords      | contains all records of the user                                                                         |
|         | selectedRecord   | selected record object                                                                                   |
| Menu    | selectedMenu     | menu object which is selected                                                                            |
|         | allMenus         | all menus informtaion                                                                                    |
|         | recommendedMenus | recommended menus information                                                                            |
| Recipe  | selectedRecipe   | selected menus recipe
|MachineLearning|	detectedMenu|	menu object which is detected by machine learning API |

### Actions of Reducer
| Reducer         | Action                                                                     | Function                                                                |
|-----------------|----------------------------------------------------------------------------|-------------------------------------------------------------------------|
| User            | login({username, password})                                                | change the User.currentUser to the selected user                        |
|                 | signup({username, password})                                               | create a user with given information                                    |
|                 | deleteUser(userID)                                                         | delete the user account                                                 |
|                 | logout()                                                                   | change the User.currentUser to null                                     |
|                 | getUserSetting(userID)                                                     | get the user's setting info                                             |
|                 | updateUserSetting({userID, sex, age, height, weight, preferences[]})       | update the user's setting along with input                              |
|                 | getUserNutritionInfo(userID)                                               | get User's nutrition info of all day                                    |
|                 | logoutUser(userID)                                                         | logout the user and redirect him to login page                          |
| Record          | createRecord({userID, menuID, date, image, calories, carbs, protein, fat}) | make new Record object                                                  |
|                 | getRecord(recordID)                                                        | get a single Record object based on the given record id                 |
|                 | getRecords(userID)                                                         | get all Records based on the given username                             |
| Menu            | getSelectedMenu(menuName)                                                  | get the menu object with menuID                                         |
|                 | getRecommendedMenus({userID, when, previousMeals[]})                       | get 5 recommended menus according to the meal time and user's nutriture |
| Recipe          | getRecipe(menuName)                                                        | get recipe with the menu name                                           |
| MachineLearning | detectMenu({menuImage})                                                    | detect the name of the menu with its image                              |


### Axios Design

| View                           | View to Model ( -> )             | Model to View ( <- ) | Model  |
|--------------------------------|----------------------------------|----------------------|--------|
| Header                         | /api/user/:id/                   | User object          | User   |
| LogIn Button                   | /api/user/signin/                | User object          | User   |
| Sign up                        | /api/user/signup/                | User Object          | User   |
|                                | /api/user/:user_id/              | User Object          | User   |
|                                | /api/user/signup/                | User Object          | User   |
| Menu Recommendation Page       | /api/record/user/:user_id/today/ | Record object        | Record |
| Past Meal Record Page          | /api/records/user/:user_id/      | Record objects       | Record |
| Previous Meal                  | /api/records/:record_id/         | Record object        | Record |
| Nutrition Analysis             | /api/record/user/:user_id/       | Record Objects       | Record |
| Confirm Detection Page         | /api/record/                     | Record Object        | Record |
| Main Page                      | /api/record/user/:user_id/       | Record Object        | Record |
| Setting                        | /api/menu/:name/                 | Menu Object          | Menu   |
| Menu Recommendation Page       | /api/menu/:menu_name/            | Menu Object          | Menu   |
| Nutrition Info and Recipe Page | /api/menu/:menu_name/            | Menu Object          | Menu   |
| Menu Recommendation Page       | /api/menu/                       | (all) Menu Object    | Menu   |
|                                | /api/menu/                       | Menu Object          | Menu   |
| Nutrition Info and Recipe page | /api/recipe/:menu_name/          | Recipe Object        | Recipe |


# Implementation Plan

[Feature task implementation plan](https://www.notion.so/7ce1f6154387495e857ebaf5de973620)

# Testing Plan


Every components, classes, and functions would be tested using the following frameworks. Unit Testing and Functional Testing will also be conducted. 

For Sprint 3 and 4, we aim to reach over 80% of code coverage, and for Sprint 5, we aim to reach 90 % of code coverage. 

- React: Enzyme, Jest
- Django: Python unit test

For Integration testing, we will use the following framework.

- Continuous Integration: Travis CI

# Reference


- proper amount of calorie intake per day based on age/sex/height/weight : [https://u-health.dobong.go.kr/hcal/metabolism.asp](https://u-health.dobong.go.kr/hcal/metabolism.asp)
- tools drawing graph using React
    
    a. [https://www.chartjs.org/](https://www.chartjs.org/)
    
    b. [https://plotly.com/javascript](https://plotly.com/javascript/react/)
    
    c. what we saw in the hw2
    
- method that checks if the DB have certain item(record) requested : [https://docs.djangoproject.com/en/3.2/ref/models/querysets/#when-querysets-are-evaluated](https://docs.djangoproject.com/en/3.2/ref/models/querysets/#when-querysets-are-evaluated)