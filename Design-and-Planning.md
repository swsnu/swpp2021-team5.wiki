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
