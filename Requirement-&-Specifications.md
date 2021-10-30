
# Kitchen Vesta
# Requirement and Specifications

Team 5: 김남기, 방슬기찬, 한만형, 홍영서

## Revision History

---

- Rev. 1.0 2021-10-16 - Initial Version
- Rev. 1.1 2021-10-30 - Revised at the Sprint #2

---

## **Project Abstract**

---

  It is quite obvious that eating healthy is of everyone’s interest just by looking at the amount of applications and web services that attempt to help you do so. Our service attempts to meet this need of customers while adding additional features that the pre existing services don’t provide. Services often just provide a meal plan for the user without providing a good way to actually keep track of what the user ate. Others that help the user keep track of their diet and nutrients do not provide meaningful recommendations on what to eat next, leaving the problem up to the users.

 Our service allows the user to keep track of what they ate just by uploading a photo of their meal. It will then automatically detect the foods in the meal OR you can write the name of the menu you had, and then our service will show the amount of nutrients in it. With data on the user’s previous meals, our service will recommend what to eat next or provide meal plans to make sure the user has a nutritionally balanced diet. The service will also keep track of the user’s previous meals so that they can easily look back at their past eating habits in the last week or month.

## **Target Customers**

---

- People who are trying to have a nutritionally balanced diet and need help keeping track of their diet

## **Competitive Landscape**

---# # # 

Diet Camera AI :

- Allows the user to take a photo of their meal. Automatically recognizes the foods in the photo and lets the user know how many calories and nutrients are in the meal.
- Helps the user keep track of their previous meals and eating habits by saving the users past meals and nutrients intake.
- However, it only helps track what the user ate and doesn’t provide balanced diet plan recommendations.

YAZIO :

- Allows the user to manually input their meal, the app then automatically calculates the amount of carbs, protein, and fat in the meal.
- Shows the amount of calories taken, calories burned, and the amount of carbs, protein, and fat taken for the day on the main page.
- Provides recipes in various categories such as foods that help grow immunity or foods with low calories.
- However, does not provide direct suggestions on what to eat.

밸런스 프렌즈 :

- Allows the user to give their meals for the day as input, then provides feedback on which nutrients are missing and which are too much.
- Provides recommendation for the next meal while staying under a fixed amount of calories for the day.
- However, does not provide a reliable way to record past meals.

30일 안에 체중 감량 :

- Provides meal plans for a month based on the user’s diet plans.

Heali AI :

- Allows the user to input their eating habits such as vegan or gluten free, and also their nutrients preference such as less fat, less sodium, and/or more protein.
- Provides meal recommendations based on the user’s preferences. Suggests some changes to the recipe if some recipes don’t exactly meet the user’s needs.
- However, it provides meal recommendations based on the user’s preferences which does not always mean a balanced diet. Also doesn’t provide a way to store the user’s previous meals and view their nutrients information.

# User Stories

---

## Log In

---

### 1. Sign in

**As a** user,
**I can** log-in at the login page,
**So that** I can access and use the service

### Exception

- username or password is wrong

### **Acceptance Test**

- Given the user filled up username and password input
- When the user hit log-in button
- Then the service should accept and redirect the user to 'Main Page' or should see 'wrong username&password notification'

### 2. Sign up

**As a** customer

**I can** sign up for the service

**So that** I utilize lots of functions of the service

### Exception

- username the user want to use is already existing

### Acceptance Test

1. Given customer filled up his/her new username&password
2. When the customer hit 'confirm-sign up' button
3. Then the customer should be able to see that he/she has been signed up

### 3. Settings

**As a** user

**I can** set my information

**So that** I can receive personalized menu recommendations 

### Acceptance Test

1. Given user has signed up
2. When the user fills out "age", "gender", "height" and "weight"
3. Then the user can see the default target calories per day, and can change it with his or her own preference
4. Then the user can set menus so that the user will not be recommended with those menus  specified (read Settings in User Story for more detail)

## Record / Recommendation

---

### 3. Record meal

**As a** User,
**I can** upload a photo of the meal I took,
**So that** the service detect the food I ate.

### Acceptance Test

1. Given the user select a photo he/she want to upload
2. When the user hit 'upload' button
3. Then the service should get the photo into the server

### 4. Manual input

**As a** user

**I can** just type in what I had for that meal

**So that** I do not need to upload the picture of it

### Acceptance Test

1. Given the user entered the information of the food of meal photo he/she uploaded
2. When the user confirms his/her input
3. Then the user should be able to see and check if his/her meal information is matched correctly

### 5. Check menu information

**As a** User,
**I can** request to the service for result of the detecting,
**So that** I can check if the result is consistent with the actual diet.

### Acceptance Test

1. Given the process of food-dectecting is done
2. When the user request for the result of detecting
3. Then the service should show up the result (food name of each and the photo)

### 6. Modify menu analyzation

**As a** User,
**I can** modify the result of detecting of the meal photo by hand-entering correct information, if the service printed incorrectly,
**So that** the service nutrition-analyze accurate diet of mine.

### Acceptance Test

1. Given the user modified all the food information she/he want to correct by hand-entering
2. When the user hit 'confirm' button
3. Then the service should accept it with proper notification

### 7. Nutrition analyze & Check nutrition information

**As a** User,
**I can** see the result of nutrition-analysis of the meal I ate,
**So that** I check nutritional information of the meal I took.

### Acceptance Test

1. Given the nutrition-analysis of the meal is done
2. When user request for the result of analysis
3. Then the service should print the result

### 8. Write review on record

**As a** User,
**I can** write a review on each meal record,
**So that** I can see the reviews when I check my previous meal records.

### Acceptance Test

1. Given the user inputs a review when recording a meal
2. When the user checks the record for that meal
3. Then the review should show up under the record.

### 9. Mark a record as liked

**As a** User,
**I can** mark any of my previous meal records as liked,
**So that** I can view my liked records on a single page.

### Acceptance Test

1. Given the user presses the like button for a record
2. When the user checks their list of liked records
3. Then the newly liked record should be added to the list.

## Menu Recommendation

---

### 10. See recommendation

**As a** User,
**I can** see a recommendation of next meal at the 'Main Page' right after log-in ,
**So that** I easily check the recommendation of the service for my next meal.

### Acceptance Test

1. Given the user is logged-in
2. When the user enter the 'Main Page'
3. Then the user should see the recommendation for his/her next meal

### 11. Recommendation for whole day

**As a** User,
**I can** see whole of recommendation for breakfast, lunch, and dinner of today at the 'Recommendation Page',
**So that** check the best recommendation of the service .

### Acceptance Test

1. Given the user is logged-in
2. When the user enter the 'Recommendation Page'
3. Then the user should be able to see the whole of meal recommendation for the day

### 12. Alternatives for recommendation

**As a** User,
**I can** see alternatives of the recommendations for breakfast, lunch and dinner,
**So that** I can have some options what to eat.

### Acceptance Test

1. Given the user is logged-in & the user in at the 'Recommendation Page'
2. When the hit 'other recommendation' button
3. Then the user sholud see alternatives of the recommendations for her/his meal

### 13. Skip the recommendation

**As** a busy worker

**I can** skip the recommendation

**So that** I can have another meal

### Scenario

1. The user presses the "skip" button on recommendation page.
2. A pop-up shows up that requires user a picture of a meal he/she took instead of the recommendation. The user is redirected to Food Record page and can upload the picture of that meal.
3. Given the menu, the recommendation of the user updated based on his/her diet, including the newly added meal.

### Exception

1. The user did not upload a photo.
2. The uploaded picture was not appropriate (the meal was not detected, etc.)

### Acceptance test

1. When the user pressed the "skip" button, a confirm-window shows up and asks the user whether he/she wants to skip the recommendation. If the user confirms, the user will be redirected to Food Record page and upload the picture of the meal he/she will eat.
2. New recommendation based on new diet is calculated and suggested to the user.
3. ~~When the user did not upload the appropriate photo, the pop-up shows again. If the user skipped the pop-up, just skip that meal then re-calculate the recommendation list. The user will be redirected to "main" page.~~

## Statistics

---

### 14. See today's statistics

**As** a user on diet

**I can** see how much calories/nutrient I took today

**So that** I can see today's progress

### Scenario

1. The user enters to the "statistics" page.
2. then clicks 'Daily' button(or as default)

### Exception

1. The user has no previous record.

### Acceptance test

1. When the user enters to the "statistics" page, the page shows the calorie goal and nutrients I took today.
2. When the user has no previous record, the page shows a message "there is no previous records".

### 15. Show weekly / monthly statistics

**As** a user on diet

**I can** see my weekly / monthly statics

**So that** I can know my diet progress

### Scenario

1. The user enters to the "statistics" page, then clicks 'Weekly' or 'Monthly' button

### Exception

1. The user has no previous record.

### Acceptance test

1. When the user enters to the "statistics" page, and then presses the "see graph" button. The page contains a button that can switch the period to "daily", "weekly" or "monthly". The page shows the graph that contains calorie the user consumed, and average informations of each ingredients.
2. When the user has no previous record, the page shows a message "there is no previous records".

### 16. Notify progress

**As** a user on diet

**I can** get a progress check message

**So that** I can see if I am doing well on my diet

### Scenario

1. The user enters to the "statistics" page.
2. The page shows a pop-up of message "Keep on track!" or "Attention on: {nutrient}".

### Exception

1. The user has no previous record.

### Acceptance test

1. When the user enters to the "statistics" page, the page shows a pop-up that contains a message "Keep on track!" if the user is taking appropriate amount of nutrients, else "Attention on: {nutrient}" if some nutrient is low of high based on the diet.
2. When the user has no previous record, the page does not send a message.

### 17. See progress

**As** a user on diet

**I can** see what I had for previous meals

**So that** I can keep track of my diet

### Scenario

1. The user enters to the "statistics" page, then presses a "see previous meals" button.
2. The user redirected to "history" page. The page contains a previous recommendations and pictures of meals.
3. If the user clicks one picture, then the user redirected to "history/:id" page that contains details of that meal.

### Exception

1. The user has no previous record or the detail page does not exist.

### Acceptance test

1. When the user enters to the "statistics" and presses a "see previous meals" button, the page redirects the user to "history" page. The page contains every pictures of previous meals.
2. When the user clicked a certain picture, then the user is redirected to "history/:id"page. The page contains the picture and nutrient informations of the meal of that {id}.
3. When there is no data or no meal that has the {id}, the page will show "there is no data" or the user will be redirected to "history" page.

## Settings

---

### 18. Change recommendation settings

**As a** user

**I can** set up and change my personal information

**So that** I can get recommendations based in my preferences

### Scenario

1. The user enters to the "settings" page. Then change the "age",  "gender", "height" and "weight" value.
2. Then modify the "calories per day" value, if the user want to change the default value calculated based on the user's information.
3. If the user has some menu that the user cannot take, enter them to "exceptions".

### Exception

1. The "age" or "gender" or "calories per day" or entered values of "exceptions" are not appropriate
    1. Age: 5 or below
    2. Calories per day: 0 or below
2. Database does not have the menu name which the user want to set as "expceptions"

### Acceptance test

1. When user enters to the "settings" page, the page will show the user's informations, containing the default or saved "age", "gender" and "exceptions" list.
2. When the user changes the "age" or "gender" or "calories per day" value, check if the value is appropriate. If not, the "save" button will be unavailable.
3. If the user entered some value in the "exceptions" input, then add it to "exceptions" list when the entered value is in the database, otherwise the entered value will not be regarded as valid input.
4. When the user presses the "save" button, the change and values along with the change will be saved, then the recommendation of the "recommendation" page will be re-calculated based on this new setting.

# **User Interface**

---

## Login / Sign Up

---

- If you are already a user, you can login with your ID and password
- If you are not a user yet, you need to sign up for Kitchen Vesta

## Main Page

---

- Recommended menu for your very next meal
- Tells you whether you have had balanced meals today, and for the last 7 days
- A button which you can see your nutrition record
    
    ### 2-1. Food Record
    
    - You can upload your meal's photograph here
    - OR you can write down which menu you just had
    - You can see the nutrition analysis of your meal here
    - In case you used automatic analysis by photograph, you can confirm the data(whether the analyzed menu is correct or not)
    - You can see your past meals for today, past 7 days, and past 1 month
        - If you click the photo, you can see detailed nutrition information your the specific meal
    
    ### 2-2. Menu Recommendation
    
    - Automatic meal recommendation for today, including breakfast, lunch and dinner
    - In case you do not like the recommended meal, you can see other menus which are also recommended
    - If you click the menu, you can see detailed nutrition information and recipe of the menu

## Nutrition Analysis Page

---

- You can see a graph of target calories, nutrition information per day and how much you have achieved today
- A graph showing your nutrition detail of the day, past 7 days and past 1 month

## Settings

---

- You can set your personal information here
- Including your age and gender
- Your target calories per day, default value is the average kcal for the same age and gender
- Foods and ingredients that you do not eat, then the food and ingredient will not be recommended for you at the menu recommendation

![UI_ver1](https://user-images.githubusercontent.com/56293671/138434095-bcc83d3f-a4f7-4f16-a2dc-bbdb1cdaa31a.png)