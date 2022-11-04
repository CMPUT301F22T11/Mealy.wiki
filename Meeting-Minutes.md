## October 12, 2022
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
- Work on the CRC cards
- Work on the Figma
- Update the Github

***

## October 19, 2022
Listed in order of priority

1. Database
2. UML
3. Stories (Not done unless unit testing is done, try to get 2 done)
4. Unit testing

Don't forget Javadoc, Do it as you code

***

## October 24, 2022
- Don't push requests to main that contain non-working code

***

## October 26, 2022
- Don’t Hardcode the size/ position/ width/ height of elements.

- Assign weight to elements

- Colours/ Themes:

- Make different Java/XML file (under resources, use it as reference for every screen)
- Use those as a template

- Add shadows behind elements

- No ingredients present in case there are no ingredients in the homescreen.

***

## October 31, 2022
- Progress update on where everyone is and what everyone has done

***

## November 2, 2022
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

## November 3, 2022
- Started working on JUnit for test cases
- Making sure everyone is following JavaDocs for comments
- UML is completed and on the Wiki
- Started merging everything onto the main branch