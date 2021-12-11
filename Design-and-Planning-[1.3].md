# Kitchen Vesta


# Document Revision History


- Rev. 1.0 2021-10-30 - Initial version
- Rev. 1.1 2021-11-13 - Revised at the Sprint #3
    - Add more intuitive explanation about System Architecture
    - Reflect revised DataBase design(ER Diagram)
    - Reflect revised Backend API
    - Reflect revised Component, Page diagram
- Rev. 1.2 2021-11-27 - Revised at the Sprint #4
    - Reflect revised DataBase design(ER Diagram)
    - Reflect revised Backend API
- Rev. 1.3 2021-12-11 - Revised at the Sprint #5
    - Reflect revised DataBase design(ER Diagram)
    - Add recommend backend API
    - Add ML API
    - Remove recipe DB model


# System Architecture

![System_Architecture drawio](https://user-images.githubusercontent.com/62380397/143591374-f6f3fbef-d417-4fda-b1bf-565ab2bce2df.png)

- Model
    - Backend
    - Django: Python Framework
    - MySQL: Database management system based one SQL
    - Python
- View
    - Axios request from Frontend to Backend
    - Restful API in Django
- Controller
    - Frontend
    - React: Javascript Library
    - Redux: Javascript Library
    - Semantic-UI: React UI Library
    - Styled Compnents
    - Css
- User sends Http request through Frontend → Frontend sends Json request to Backend → Django communicates with Database and do the requested job → Django sends Json response to Frontend → User receives Http response from Frontend

---

# Design Details

## Frontend


### UI Requirements

![Frontend_UML drawio (1)](https://user-images.githubusercontent.com/62380397/143592646-f9834b9e-4c0e-45ff-98f1-4d8020358e40.png)


### **Pages**

![Page Diagram.drawio.png](https://user-images.githubusercontent.com/62380397/141606630-b6df9037-b0b3-443b-ab36-4100f455145a.png)

### **Components**

![Component Diagram.drawio.png](https://user-images.githubusercontent.com/62380397/141606632-ad0e076d-0128-4a96-93c2-a43df7b35675.png)

- Header
    - Included in all pages
    - If the user clicks `main-page-button`, the user will be redirected to `Main Page (/main)`
    - If the user clicks `logout-button`, the user will be redirected to `Login Page (/login)`
- StatsWeekly
    - should be given the user's nutrition/calorie info of the week from the <Nutrition Analysis> Container by props
- StatsMonthly
    - it shows visual statistics by sub-component <SpecificMonth> so that the user can select the month of the past to check out
- SpecificMonth
    - it should be given the nutrition/calorie records of the selected month from <StatsMonthly> by props

## Backend

---

### Model ER-Diagram

![Backend ER Diagram drawio](https://user-images.githubusercontent.com/62380397/145669558-5e1f60eb-8fc5-4c31-baa1-4eb2d8c51442.png)

## Backend API
|Model                   |API                                  |GET                                                    |POST                                                     |PUT                                                    |DELETE                                                   |JSON Body                                                                                                                                                                                                                                       |
|------------------------|-------------------------------------|-------------------------------------------------------|---------------------------------------------------------|-------------------------------------------------------|---------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|User                    |/api/user/signup/                    |X                                                      |Create new user                                          |X                                                      |X                                                        |{ username: string, password: string, age: int, sex: boolean, height: int, weight: int, target_calories: int, }                                                                                                                                                                                      |
|                   |/api/user/signup/:username/                    |Check the username is available                                                      |X                                          |X                                                      |X                                                        |Response Json Body { availability: boolean }                                                                                                                                                                                                          |
|"                       |/api/user/signin/                    |X                                                      |Log in                                                   |X                                                      |X                                                        |{ username: string password: string }                                                                                                                                                                                                           |
|"                       |/api/user/signout/                   |Log out                                                |X                                                        |X                                                      |X                                                        |                                                                                                                                                                                                                                                |
|"                       |/api/user/resign/                    |X                                                      |X                                                        |X                                                      |Delete user's account                                    |                                                                                                                                                                                                                                                |
|"                       |/api/user/profile/                   |Get user profile                                       |X                                                        |Edit user profile                                      |X                                                        |Request Json Body(PUT) { username: string age: int sex: boolean height: int weight: int preference: list of string }  Response Json Body(GET, PUT) { username: string age: int sex: boolean height: int weight: int preference: list of string }|
|UserNutrition           |/api/nutrition/:date/                |Get user's nutrition information of the day            |Create user's nutrition info of the day                  |Update(edit) user's nutrition information of the day   |X                                                        |Request URL Format: /api/nutrition/YYYY-MM-DD/  Request Json Body (POST, PUT) { calories: int carbs: int protein: int fat: int }  Response Json Body (GET, POST, PUT) { calories: int carbs: int protein: int fat: int }                        |
|                  |/api/nutrition/                         |Get all of the existing userNutrition record of the user who is requesting                                        |X                                        |X                                                      |X                                                        |Response Json Body (GET) {[{date: 'YYYY-MM-DD', calories: int, carbs: int, protein: int, fat: int}, ...]}|
|Record                  |/api/record/                         |Get all record                                         |Create new record                                        |X                                                      |X                                                        |Request Json Body (POST) { menu_id: int recipe_id: int review: string liked: boolean date: string("YYYY-MM-DD") image: string(image URI) }  Response Json Body { id: int user_id: int menu_id: int recipe_id: int review: string liked: boolean date: string image: string }|
|"                       |/api/record/:record_id/              |Get record of :record_id                               |X                                                        |X                                                      |X                                                        |Response Json Body { id: int user_id: int menu_id: int recipe_id: int review: string liked: boolean date: string image: string }                                                                                                                |
|"                       |/api/record/user/:user_id/           |Get all records of user :user_id                       |X                                                        |X                                                      |X                                                        |Response Json Body { id: int user_id: int menu_id: int recipe_id: int review: string liked: boolean date: string image: string }                                                                                                                |
|"                       |/api/record/:record_id/review/       |Get review of the user :user_id with record :record_id |Create review of the user :user_id with record :record_id|Edit review of the user :user_id with record :record_id|Delete review of the user :user_id with record :record_id|Request Json Body (POST, PUT) { review: string }  Response Json Body { id: int user_id: int menu_id: int recipe_id: int review: string liked: boolean date: string image: string }                                                              |
|"                       |/api/record/:record_id/liked/        |X                                                      |X                                                        |Toggle the liked field of the record :record_id        |X                                                        |Response Json Body { id: int user_id: int menu_id: int recipe_id: int review: string liked: boolean date: string image: string }                                                                                                                |                                                                                                                                                                                                     |
|Menu                    |/api/menu/                           |Get all menus                                          |X                                                        |X                                                      |X                                                        |Response Json Body { id: int name: string calories: int carbs: int protein: int fat: int image: string }                                                                                                                                        |
|"                       |/api/menu/:menu_name/                |Get menu corresponding with string parameter :menu_name|X                                                        |X                                                      |X                                                        |Response Json Body { id: int name: string calories: int carbs: int protein: int fat: int image: string }                                                                                                                                        |
|"                       |/api/recommend/:date/                |Get menu recommendations corresponding with date :date|X                                                        |Change main recommendation for the corresponding meal                                                      |X                                                        |Response Json Body { id: int name: string calories: int carbs: int protein: int fat: int image: string recipe: string ingredient: string } for 15 meals                                                                                                                                        |
|"                       |/api/recommend/:date/count/                |Get total count of meals(not snacks) corresponding with date :date|X                                                        |X                                                      |X                                                        |Response Json Body { count_all: int }                                                                                                                                         |
|ML                    |/api/ml/detection/                           |Get ML detection for the image                                          |X                                                        |X                                                      |X                                                        |Response Json Body { detectedMenu: string }                                                                                                                                        |
- We follow RESTful API

## Frontend Description

### **Page**

*[Authorization related]*

### Sign up **(/signup)**

- user can create a new account at this page
- by filling up `username-input` & `password-input`  and then hitting `register-button`, the user's new account is created
- the user can check if the user name he entered already exist by `check-username-button`
- if the user's registration is accepted, he/she is redirect to setting page(/setting)
- if the user clicks `login-page-button`, he/she is redirected to Login page(/login)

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
- If the user clicks the image for the next recommended meal, they are redirected to `Nutritional Info and Recipe (/recipe/:menuName/:idx)`

*[Record related]*

### Past Meal Record Page (/history)

- Show all previous `<Record/>` in a single list `<Records/>`. The picture of each record will be shown in a list.
- If the user clicks a `previous-meal-detail-button` in a single record, the user will be redirected to `Previous meal` page.
- If the user clicks a `logout-button`, the user will be logged out then redirected to the `/login` page.
- If the user clicks a `food-record-button`, the user will be redirected to `/record` page.
- Components included: `<Records/>`, `<Record/>`
- If the user toggles a `liked-records-button`, only records that the user liked will be shown. If the button toggled again, all records will be shown as before.

### Previous Meal (/history/:id)

- Show detailed informations of the selectedRecord of the `:id`.
- Show the image of the meal and the nutritional information, and the date information.
- Show the review of the meal created at `Confirm Detection Page (/confirm)`
- If the user has not created a review, the user can create it with `create-review-button`
- Can edit or delete the review with `edit-review-button`, `delete-review-button`
- If the user clicks a `back-to-records-button`, the user will be redirected to the `/history` page.
- If the user toggles a `like-button`, the record will will be added to highlights. It can be removed when the button toggled again.

### **Food Record (/record)**

- Allows the user to upload a photo of their meal and view the photo they uploaded.
- If the user clicks `upload-photo-button` after uploading a photo, they are redirected to `Confirm Detection (/confirm)`**.**
- If the user clicks `main-page-button`, they are redirected to `Main Page (/main)`.

### **Confirm Detection (/confirm)**

- Displays the image the user uploaded in the `Food Record Page (/record)` ****along with the type of foods in the image and the meal's total calorie, carbs, proteins, and fat. This information is first generated by the service by inspecting the meal image.
- If the detection result(food type, calories, etc) is correct, the user clicks `confirm-button`. Then this meal is added to `<Record/>` and the user is redirected to `Past Meal Record Page (/history)`.
- If the user clicks `confirm-button`, user's nutriture information will be updated in the backend.
- If the detection result is wrong, the user clicks `edit-result-button`. The user then manually inputs the correct food name and the meal is added to `<Record/>`. If the user confirms, the user is then redirected to ****`Past Meal Record Page (/history)`**.**
- If the user clicks `main-page-button`, they are redirected to `Main Page (/main)`
- Can write a review of the meal at the `review-text` area.
- The user can create a review here, or can create/edit/delete it later at `Previous Meal Page(/history/:id)`

### Statistics (/statistics)

- at this page the user can check out his/her nutritional records daily/weekly/monthly
- also, the user can check the calorie he/she ate at the day, with the target calorie he/she set
- when the user is located in this page, it pop-up the notification which advise him/her on nutrient management
- when the user clicks one of the `daily-record-button`/`weekly-record-button`/`monthly-record-button`, the nutrition/calorie statistics on selected period is displayed with visual graph. **In default**, this page shows the statistics on daily intake.
- the user also can see analysis of any past month by clicking related button
- if the user clicks `main-page-button`, he/she is redirected to main page

*[Recommendation Related]*

### Setting (/**setting**)

- registered user can set all his/her required information at this page
- this page shows his/her information that was set before
- if the user has never set his/her information, the value of each is 'undefined'
- the user can set his/her sex, age, height, weight
- the user can set his/her daily goal of calorie
- the user can set the food he/she can't eat
- if the user clicks `confirm-button` after setting or editing his/her information, the page is reloaded and the changes are saved
- if the user clicks `main-page-button`, he/she is redirected to main page

### **Menu Recommendation (/recommendation)**

- Show meal recommendation for today, including Breakfast, Lunch and Dinner
- If the user clicks `other-meal-breakfast-button`, the user can see other recommendation for breakfast
- If the user clicks `other-meal-lunch-button`, the user can see other recommendation for lunch
- If the user clicks `other-meal-dinner-button`, the user can see other recommendation for dinner
- If the user clicks `nutrition-recipe-button` for each recommended meal, it will be redirected to Nutritional Info and Recipe page (`/recipe`)
- If the user clicks `main-page-button`, it will be redirected to Main Page (`/main`)

*[Meal Nutrition and Recipe Related]*

### **Nutritional Info and Recipe (/recommendation/:menu_name)**

- Show nutritional information and recipe for the meal with `:menu_name`
- If the user clicks `meal-recommendation-button`, it will be redirected to Meal Recommendation page (`/recommendation`)

### States of Reducer
|Reducer                 |State                                |Description                                            |
|------------------------|-------------------------------------|-------------------------------------------------------|
|User                    |currentUser                          |selected user information                              |
|"                       |userNutritions                       |all user's nutrition information                       |
|"                       |userNutrition                        |contains user's current nutriture                      |
|"                       |userRecords                          |contains all records of the user                       |
|"                       |selectedRecord                       |selected record object                                 |
|"                       |selectedReview                       |selected review from the record                        |
|Menu                    |selectedMenu                         |menu object which is selected                          |
|"                       |allMenus                             |all menus informtaion                                  |
|"                       |recommendedMenus                     |recommended menus information                          |
|"                       |count                                |current count of meals(not snacks) for the day         |
|MachineLearning         |detectedMenu                         |menu object which is detected by machine learning API  |
|Record                  |userRecords                          |record objects of all of the users                     |
|"                       |selectedRecord                       |selected record object                                 |
|"                       |selectedReview                       |selected review object                                 |

### Actions of Reducer
|Reducer                 |Action                               |Function                                               |
|------------------------|-------------------------------------|-------------------------------------------------------|
|User                    |login({username, password})          |change the User.currentUser to the selected user       |
|"                       |signup({username, password})         |create a user with given information                   |
|"                       |deleteUser(userID)                   |delete the user account                                |
|"                       |logout()                             |change the User.currentUser to null                    |
|"                       |getUserProfile(userID)               |get the user's setting info                            |
|"                       |editUserSetting({userID, sex, age, height, weight, preferences[]})|update the user's setting along with input             |
|UserNutrition           |updateNutrition({userID, calories, carbs, protein, fat})|update nutriture of the user with the given nutrition info|
|"                       |getNutrition(userID)                 |get nutriture of the user with userID                  |
|Record                  |createRecord({userID, menuID, date, image, calories, carbs, protein, fat})|make new Record object                                 |
|"                       |getRecord(recordID)                  |get a single Record object based on the given record id|
|"                       |getRecords(userID)                   |get all Records based on the given username            |
|"                       |createReview({userID, recordID, reviewText})|make a new Review object                               |
|"                       |editReview({userID, recordID, editText})|edit the Review with                                   |
|"                       |deleteReview({userID, recordID})     |delete the Review of the user with recordID            |
|"                       |getReview({userID, recordID)         |get the Review of recordID made by user with userID    |
|Menu                    |getSelectedMenu(menuName)            |get the menu object with menuID                        |
|"                       |getRecommendedMenus({userID, when, previousMeals[]})|get 5 recommended menus according to the meal time and user's nutriture|
|"                       |getCountAll({date})|get the current number of meals the user had for the date|
|"                       |changeRecommenation({date, idx})|change the main recommendation for the date with index|
|MachineLearning         |detectMenu({menuImage})              |detect the name of the menu with its image             |


### Axios Design
|View                    |View to Model ( -> )                 |Model to View ( <- )                                   |Model        |
|------------------------|-------------------------------------|-------------------------------------------------------|-------------|
|Header                  |/api/user/:id/                       |User object                                            |User         |
|LogIn Button            |/api/user/signin/                    |User object                                            |User         |
|Sign up                 |/api/user/signup/                    |User Object                                            |User         |
|"                       |/api/user/:user_id/                  |User Object                                            |User         |
|"                       |/api/user/signup/                    |User Object                                            |User         |
|Menu Recommendation Page|/api/record/user/:user_id/today/     |Record object                                          |Record       |
|Past Meal Record Page   |/api/records/user/:user_id/          |Record objects                                         |Record       |
|Previous Meal           |/api/records/:record_id/             |Record object                                          |Record       |
|Nutrition Analysis      |/api/record/user/:user_id/           |Record Objects                                         |Record       |
|Confirm Detection Page  |/api/record/                         |Record Object                                          |Record       |
|Confirm Detection Page  |/api/record/:record_id/review/       |Review of the Record                                   |Record       |
|Previous Meal Page      |/api/record/:record_id/review/       |Review of the Record                                   |Record       |
|Main Page               |/api/record/user/:user_id/           |Record Object                                          |Record       |
|"                       |/api/recommend/:date/                |Menu Objects                                           |Menu       |
|"                       |/api/recommend/:date/count/          |Integer                                                |User       |
|Setting                 |/api/menu/:menu_name/                |Menu Object                                            |Menu         |
|Menu Recommendation Page|/api/menu/:menu_name/                |Menu Object                                            |Menu         |
|Nutrition Info and Recipe Page|/api/menu/:menu_name/                |Menu Object                                            |Menu         |
|Menu Recommendation Page|/api/menu/                           |(all) Menu Object                                      |Menu         |
|"                       |/api/menu/recommend/                 |Menu Object                                            |Menu         |
|"                       |/api/nutrition/:user_id/             |Nutriture Object                                       |UserNutrition|
|Confirm Detection Page  |/api/nutrition/:user_id/             |                                                       |UserNutrition|


# Implementation Plan


### Feature task implementation plan
|Page                    |Feature                              |Task                                                   |Sprint       |Person in chage|
|------------------------|-------------------------------------|-------------------------------------------------------|-------------|---------------|
|Login                   |Login                                |implement login feature                                |3            |남기             |
|"                       |                                     |implement redirection                                  |2            |남기             |
|Previous Meal           |Record Detail                        |get nutritional informations                           |4            |남기             |
|"                       |                                     |implement redirection                                  |3            |남기             |
|"                       |                                     |show the image and date of the RecordDetail object     |3            |남기             |
|Past Meal Record        |Records                              |show record objects                                    |3            |남기             |
|"                       |                                     |show single record                                     |3            |남기             |
|Menu Recommendation     |<Meal/>                              |show one single meal                                   |3            |영서             |
|"                       |<MealList/>                          |show meal list, get menu recommendation according to the user's nutriture|3            |영서             |
|"                       |                                     |update menu recommendation according to the user's nutriture|3            |영서             |
|Nutritional Info and Recipe|<Nutrition/>                         |get nutritional information of the selected menu       |3            |영서             |
|"                       |<Recipe/>                            |get recipe of the selected menu                        |4            |영서             |
|Sign up                 |/signup                              |Implement signing up                                   |4            |슬기찬            |
|Statistics              |Pop-up notification                  |show pop-up notification which advise user on nutrition-balenced diet|5            |슬기찬            |
|"                       |<StatsMonthly>                       |draw graph about nutrition(calorie) intake for the month|5            |슬기찬            |
|"                       |<StatsWeekly>                        |draw graph about nutrition(calorie) intake for last week|4            |슬기찬            |
|"                       |<StatsDaily>                         |draw graph about nutrition/calorie intake for the day  |3            |슬기찬            |
|Setting                 |<div: current setting info>          |represent the current setting info of the user         |3            |슬기찬            |
|"                       |Check and Edit user setting          |except for food-preference                             |3            |슬기찬            |
|                        |                                     |including food-preference                              |4            |               |
|                        |Show recommeding calorie&nutrient intake|                                                       |4            |               |
|                        |Customizing user's own daily target calorie&nutrient intake|                                                       |4            |               |
|Main                    |<MealList/>, <PastNutritionInfo/>    |Show recommended next meal and nutrition summary       |4            |만형             |
|"                       |Redirect to Food Record              |redirect to Food Record                                |3            |만형             |
|Food Record             |Upload & View Food Image             |                                                       |4            |만형             |
|"                       |Redirect to Confirm Detection        |                                                       |3            |만형             |
|Confirm Detection       |Write a review for the meal          |                                                       |4            |영서             |
|"                       |Edit a review for the meal           |                                                       |4            |영서             |
|"                       |Delete a review for the meal         |                                                       |4            |영서             |
|"                       |Detect the name of the menu using ML API|connect ML API with our project                        |5            |남기, 영서         |
|"                       |Show the meal image, detected meal name, and nutritional information|                                                       |4            |만형             |
|"                       |Edit the meal name if the detection result is wrong|                                                       |4            |만형             |
|                        |Customizing user's own daily target calorie&nutrient intake|including food-preference                              |4            |               |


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
    - a. [https://www.chartjs.org/](https://www.chartjs.org/)
    - b. [https://plotly.com/javascript](https://plotly.com/javascript/react/)
- method that checks if the DB have certain item(record) requested : [https://docs.djangoproject.com/en/3.2/ref/models/querysets/#when-querysets-are-evaluated](https://docs.djangoproject.com/en/3.2/ref/models/querysets/#when-querysets-are-evaluated)