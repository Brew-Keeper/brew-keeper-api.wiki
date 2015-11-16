## MODELS

(R) indicates required field

(C) indicates calculated field

**User**
* `id` (R)
* `username`(R)
* `password` (R)
* `email` (R)
* `first_name`
* `last_name`

(stretch)
* `audio`
* `bean_amount_unit_pref`
* `water_amount_unit_pref`
* `temp_unit_pref`


**Recipe** (plural `recipes` instead of `recipe_list`)
* `id` (R) (C)
* `created_on` (timestamp) (R) (C)
* `last_brewed_on` (timestamp) (R) (C)
* `user` (R) (Specified in URL)
* `title` (max_length=50) (R)
* `orientation` (max_length=8)
* `rating`  
* `general_recipe_comment`
* `bean_name` (max_length=50)
* `roast`  (max_length=15)
* `grind`  (max_length=30)
* `total_bean_amount` (float)
* `bean_units`  (max_length=12)
* `water_type`  (max_length=50)
* `total_water_amount`
* `water_units`  (max_length=12)
* `temp`
* `brew_count` (R)
* `total_duration` (R) (C)
* `average_rating` (visible on public recipes only)


(stretch):
* `max_bean_amount`
* `min_bean_amount`
* `water_amount_min`
* `water_amount_max`
* `max_temp`
* `min_temp`
* `max_total_duration` (R) (C)
* `min_total_duration` (R) (C)
* `public_status`
* `creator_list` (ManyToMany(User))
* `category`
* `sponsored`

**Step**
* `id` (R) (C)
* `recipe` (Specified in URL)
* `step_number`
* `step_title`  (max_length=50)
* `step_detail`  (max_length=255)
* `duration`  
* `water_amount`
* `water_units`

(stretch)
* `min_duration`
* `max_duration`

**BrewNote**
* `id` (R) (C)
* `recipe` (R) (Specified in URL)
* `body` (R)
* `timestamp` (R) (C)


**PublicComment**
* `user` (R)
* `recipe` (R)
* `public_comment` (R)

(stretch)
* `timestamp` (R) (C)

**PublicRating**
* `user` (R)
* `recipe` (R)
* `public_rating` (R)

## ENDPOINTS
**NOTE: all prefixed with `https://brew-keeper-api.herokuapp.com/api`**

##### `/user/`
- POST
    - `username`
    - `password`
    - `email`
    - return `id` (may not be necessary)
- PUT/PATCH
    - `deactivate` (stretch goal)

##### `/user/{username}` (authentication required)
TBD

##### `/user/{username}/recipes/` (authentication required)
- POST
    - ALL THE FIELDS
- GET
    - `username`
    - `user_id`
    - `recipe_list`
        - `id`
        - `title`
        - `bean_name`
        - `roast`
        - `rating`
        - `last_brewed_on`
        - `created_on`
        - `public_status` (stretch)
    - `combined_rating`

- QUERYSTRINGS
    - `?search=MYQUERYSTRING
        - includes: `title`, `bean_name`, `roast`, `step_body`, `body` (brewnote_body)
    - `?ordering={see below}
        - `rating`
        - `average_rating`
        - `brew_count`
        - `created_on`

##### `/user/{username}/recipes/{recipe_id}/` (authentication required)
- GET
    - all fields for `recipe_id`
    - `combined_rating`
- PATCH
    - `recipe_id`
    - changed fields

##### `/user/{username}/recipes/{recipe_id}/steps/` (authentication required)
- GET (list)
- POST
    - `step_title`
    - `step_detail`
    - `duration`

##### `/user/{username}/recipes/{recipe_id}/steps/{step_id}` (authentication required)
- GET
- PUT/PATCH
- DELETE

##### `/user/{username}/recipes/{recipe_id}/brew_notes/` (authentication required)
- GET (list)
- POST
    - `body`

##### `/user/{username}/recipes/{recipe_id}/brew_notes/{brew_note_id}` (authentication required)
- GET
- PUT/PATCH
    - `body`


##### `/register/`
- POST
    - `username`
    - `password`
    - `email`

##### `/login/`
- POST
    - `username`
    - `password`

(will return a token)


##### `/logout/`
- POST
    - `token`


##### `/change-pw/`
- POST
    - `username`
    - `old_password`
    - `new_password`


**Special Endpoints for user = 'public':**
##### `/users/public/recipes/`
- GET
    - same as user
- POST
    - comes from making recipe public

##### `/users/public/recipes/{recipe_id}`
- GET
    - all the fields

##### `/users/public/recipes/{recipe_id}/steps/
- POST
    - all the step fields

##### `/users/public/recipes/{recipe_id}/ratings/`
- POST
    - `public_rating`

##### `/users/public/recipes/{recipe_id}/comments/`
- POST
    - `public_comment`