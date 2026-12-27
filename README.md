# MEN Project Kickoff: Idea & Data Brainstorming

## 1. Brainstorm Project Ideas

- Idea 1: Recipe Sharing Platform — recipes and ingredients
- Idea 2: Restaurant Discovery — restaurants and reviews
- Idea 3: Small Business Inventory System — products and stock movements

## 2. Choose a Project

**What is your application about?**
A platform for sharing recipes and ingredients.

**Who would use your application?**
For everyone who loves cooking, and for all food enthusiasts who wish to save and share their favorite recipes.

**What problem does your application solve, or what does it help users accomplish?**
It helps users keep their recipes in one place and share them with a community instead of losing them in notebooks or messages.

**What are three things users should be able to do in your application?**

- Create and publish a new recipe
- Browse and read other users' recipes
- Edit and delete their own recipes.

## 3. Brainstorm Your Data

### Your First Additional Schema: Recipe

- title — String
- description — String
- ingredients — Array
- instructions — String
- category — String
- imageUrl — String

### Your Second Additional Schema: Review

- author — ObjectId (references User)
- rating — Number (1–5)
- comment — String

## 4. Think About Your User Schema

- Username - String
- Password
- A list of saved items

**What additional information, if any, would you like to store about your users?**

- Username - String
- Password
- A list of saved items

**Would your application benefit from different user roles?**

No. One type of user is enough. Every signed-in user can create recipes and write reviews.

**If yes, what would those roles be, and what could each role do?**

N/A

## 5. Think About Relationships

**Which of your schemas will be related to the User schema?**

Recipe and Review.

**Describe the relationship in a sentence.**

Each recipe belongs to the user who created it, and each review belongs to the user who wrote it.

## 6. Think About Functionality and Permissions

**Which model will have full CRUD functionality?**

Recipe.

**What actions should require a user to be signed in?**

- Creating a new recipe
- Editing or deleting a recipe
- Adding a review to a recipe

## 7. Choose a Visual Theme

**Which style would suit your application?**

Warm and welcoming.

**What colors would you like to use?**

Warm orange, cream, and soft brown.

**Are there any websites or applications that inspire you?**

AllRecipes and Tasty.

## 8. Explore Stretch Goals

**Are there any additional features or APIs you would be interested in exploring?**

- A nutrition API to fetch nutritional information for recipes
- An image upload service so users can upload their own recipe photos

**How would these features benefit your application's users?**

They help users see nutritional values and share attractive photos of their dishes.

## 9. Start Thinking About User Stories

1. As a user, I want to create a new recipe so that I can share it with the community.
2. As a user, I want to browse other users' recipes so that I can find new ideas to cook.
3. As a user, I want to edit or delete my own recipe so that I can fix mistakes or remove recipes I no longer want.
