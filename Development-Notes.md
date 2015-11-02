## Models

**User**
* `id`
* `username`
* `password`
* `email`
* `first_name`
* `last_name`
* `audio`
* `bean_amount_unit_pref`
* `water_amount_unit_pref`
* `temp_unit_pref`


**Recipe** (plural `recipes` instead of `recipe_list`)
* `id`
* `created_on` (timestamp)
* `last_brewed_on` (timestamp)
* `user`
* `creator_list` (ManyToMany(User))
* `title`
* `category`
* `orientation`
* `user_rating`
* `general_recipe_comment`
* `public_status`
* `sponsored`
* `bean_type`
* `bean_roast`
* `grind`
* `max_grind`
* `min_grind`
* `bean_amount`
* `max_bean_amount`
* `min_bean_amount`
* `bean_units`
* `temp`
* `max_temp`
* `min_temp`
* `temp_units`
* `water_amount`
* `water_amount_min`
* `water_amount_max`
* `water_amount_units`
* `water_type`
* `steps`
* `brew_notes`
* `brew_count`

calculated fields:
* `total_duration`
* `max_total_duration`
* `min_total_duration`


**Step**
* `id`
* `step_title`
* `step_detail`
* `duration`
* `min_duration`
* `max_duration`

**BrewNote**
* `id`
* `body`
* `timestamp`
* `recipe`

**PublicRecipe**
* `public_ratings`
* `public_comments`

**Comment**
* `user`
* `body`
* `timestamp`

**Rating**
* `user`
* `rating`

## ENDPOINTS
**NOTE: all prefixed with `https://brew-keeper-api.herokuapp.com/api/`**

##### `/user/`
- POST
    - `username`
    - `password`
    - `email`
    - return `id` (may not be necessary)
- PUT/PATCH
    - `deactivate` (stretch goal)

##### `/user/{username}` (authentication required)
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
        - `public_status`

##### `/user/{username}/recipes/` (authentication required)
- POST
    - ALL THE FIELDS

##### `/user/{username}/recipes/{recipe_id}/` (authentication required)
- GET
    - all fields for `recipe_id`
- PATCH
    - `recipe_id`
    - changed fields

##### `/user/{username}/recipes/{recipe_id}/steps/` (authentication required)
- POST
    - `step_title`
    - `step_detail`
    - `duration`

##### `/user/{username}/recipes/{recipe_id}/steps/{step_id}` (authentication required)
- PUT/PATCH

##### `/user/{username}/recipes/{recipe_id}/brew_notes/` (authentication required)
- POST
    - `body`

##### `/user/{username}/recipes/{recipe_id}/brew_notes/{brew_note_id}` (authentication required)
- PUT/PATCH
    - `body`

##### `/public/recipes/`
- GET
    - same as user
- POST
    - comes from making recipe public

##### `/public/recipes/{recipe_id}`
- GET
    - all the fields

##### `/public/recipes/{recipe_id}/ratings`
- POST
    - `rating`

##### `/public/recipes/{recipe_id}/comments`
- POST
    - `body`