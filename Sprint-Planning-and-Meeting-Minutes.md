## October 12, 2022
- Members not present: None
Backlog:
- Each story is numbered, tracked, risk level
- Each story has acceptance criteria, summary of what it looks like
- Criteria: to complete story what needs to be done
- Story points 
- Add label for stories to be done before halfway checkpoint

Storyboard:
- Add screen names (homescreen.java etc)
- Add flows between screen
- Brief statements and comments about what the screen is about and how it functions
- More detailed
- Hierarchy in Figma
- Images of ingredients and icons

CRC cards:
- Use a tool for CRC cards
- Base class at top, arrows direct to extended classes 
- Double ended collaborators

***

## October 13, 2022
- Members not present: None
- Work on the CRC cards
- Work on the Figma
- Update the Github

***

## October 19, 2022
- Members not present: None
Listed in order of priority

1. Database
2. UML
3. Stories (Not done unless unit testing is done, try to get 2 done)
4. Unit testing

Don't forget Javadoc, Do it as you code

### User Stories Planned:
> US 01.01.01
> As a meal planner, I want to add an ingredient, with a brief description, best before date, location, amount, unit, and ingredient category. 

> US 01.05.01
> As a meal planner, I want to see a list of my ingredients.

> US 01.06.01
> As a meal planner, I want to sort the list of ingredients by description, best before date, location, and ingredient category.

> US 02.01.01
> As a meal planner, I want to add a recipe, with title, preparation time, number of servings, recipe category, comments, photograph, and list of ingredients.

> US 02.02.01
> As a meal planner, I want to add an ingredient to a recipe, with a brief description, amount, unit, and ingredient category.

> US 02.07.01
> As a meal planner, I want to see a list of my recipes.

> US 02.08.01
> As a meal planner, I want to sort the list of recipes by title, preparation time, number of servings, or recipe category.

***

## October 24, 2022
- Members not present: None

- Don't push requests to main that contain non-working code
User Stories:
Same as previous week

***

## October 26, 2022
- Members not present: None

- Don’t Hardcode the size/ position/ width/ height of elements.

- Assign weight to elements

- Colours/ Themes:

- Make different Java/XML file (under resources, use it as reference for every screen)
- Use those as a template

- Add shadows behind elements

- No ingredients present in case there are no ingredients in the homescreen.

### User stories:
> US 01.02.01
> As a meal planner, I want to view an ingredient and its details.

> US 01.03.01
> As a meal planner, I want to edit the details of an ingredient.

> US 01.04.01
> As a meal planner, I want to delete an ingredient.

> US 02.03.01
> As a meal planner, I want to delete an ingredient from a recipe.

> US 02.04.01
> As a meal planner, I want to view a recipe and its details.

> US 02.05.01
> As a meal planner, I want to edit the details of a recipe, including the ingredients.

> US 02.06.01
> As a meal planner, I want to delete a recipe.

***

## October 31, 2022
- Members not present: None
- Progress update on where everyone is and what everyone has done

***

## November 2, 2022
- Members not present: None
- CRC cards: add stuff for entity classes (not just UI)
- recipe responsibility should not remove stuff, that should be of recipe controller (controller should remove edit) 
- all entity classes should have a controller to create edit and delete (NOT display)
- Recipe should have recipe controller for collaborator, and meal planner, ingredient storage -> too many collaborators as of now
- If something is used in something else, put it in collaborators, not responsibilities. responsiblity is displaying stuff (ingredients)
- We need to show character limit for input (like comments and stuff)
- settings menu for categories -> able to change spinner
- change image in recipe entry from BOTH from gallery and camera
- validation in all fields (recipe entry)
---RUBRIC---
- All feedback should be addressed -> done by demo (CRC cards)
- Code should be commented, follow coding conventions, function names CamelCase,
- Javadoc for everything
- Test cases consistent with user stories, should be logically correct, cover edge cases
- Realistic data
- UML for whole app (can be changed, just need to exist), covers all entity classes, fragments should consistent
- Do meeting minutes every (today, tomorrow, friday)

### User Stories:
> US 01* and 02* completed

***

## November 3, 2022
- Members not present: None
- Started working on JUnit for test cases
- Making sure everyone is following JavaDocs for comments
- UML is completed and on the Wiki
- Started merging everything onto the main branch

### User Stories:
> US 01* and 02* completed

***

## November 6, 2022
- Members not present: None
- No week will be done over reading week

***

## November 16, 2022
- Members not present: Jakob Lau (sick)
- Demo and reviewed the comments from the half-way checkpoint. Our score was 8.33/15

### User Stories:
> US 03.01.01
> As a meal planner, I want to make a meal plan, for several upcoming days of meals, based on choosing from my recipes or individually from my ingredient storage.

> US 04.01.01
> As a meal planner, I want to view a shopping list of ingredients that I need to buy, based on my ingredient storage and meal plan.

> US 04.02.01
> As a meal planner, I want each ingredient on the shopping list to show its description, amount, unit, and ingredient category.
***

## November 23, 2022
- Members not present: None
- Some user stories not tested (i.e. sorting).
- removeRecipeIngredients fails: View is null and can therefore not be clicked...at com.example.mealy.RecipeIngredientTest.removeRecipeIngredients(line 248)
- The following are comments on the UML Diagram:
Your UML class diagram is detailed. Classes and associations are mostly easy to follow. Overall, everything is nicely arranged and looks very clean. However, some classes contain trivial attributes and methods that are unnecessary for grading. For example, UI widgets like buttons, and initialization methods take up a lot of space. Removing them could allow grading much easier. The way you show a class is-a fragment (or a DialogFragment) is incorrect. Either add a class DiaglogFragment and use an arrow to show inheritance or don't use anything at all. Having a self-association with the label 'fragment' is wrong. I don't understand the composition between Recipe Comparator classes with RecipeList. How is it a composition? On the other hand, the IngredientList simply uses them, which seems correct to me. But I don't like the way you show it. You cannot put a box around classes and use one association. Again, you cannot group classes using a square and use a single association. 
Please use the correct types. For example, RecipeIngredientList should have an ArrayList of RecipeIngredient object. Not a single variable. Your code has the correct type, but the UML is not. The same comment applies to the Recipe class as well.
Why is that RecipeIngredient and Ingredient different? Should not some properties can be inherited from the Ingredient? You are losing OO aspects in your design.I cannot find RecipeClickFragment and RecipeViewFragment in the code base. Even if they are there, how come they are aggregated to an ArrayAdapter (RecipeList)? ArrayAdapter is responsible for getting a list of items and displaying them in a ListView (or something similar). Fragments are inflated from an Activity. Maybe your fragment should have aggregated with some sort of Activity.

***

The following are presentation notes:
- Demo ability
- Polished
- Clear and coherent
- Motivated
- Compelling, holds attention, tells a story
- Coverage of features logically organized by customer usage
- Well explained user interface
- Easy to follow user roles
- Realistic data and inputs
- All members present
- Team well coordinated in demo
- Within time limit
- No misspellings
- Clear vocals from everyone
- Eye contact, rarely consulting or reading notes
- Involves the audience
- Good and concise responses to questions"

### User Stories:
> US 03.02.01
> As a meal planner, I want to scale my recipes to adjust the number of servings for the meal plan.

> US 04.03.01
> As a meal planner, I want to sort the shopping list of ingredients by description or  category.

> US 04.04.01
> As a meal planner, I want to note that I have picked up an ingredient on the shopping list.

> US 04.05.01
> As a meal planner, I want to add ingredients I have picked up to my ingredient storage, reminding me to complete details like location, actual amount, and unit.

***


***