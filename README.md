# MEN Project Kickoff: Idea & Data Brainstorming

## 1. Brainstorm Project Ideas

- Idea 1: Recipe Sharing Platform — recipes and ingredients
- Idea 2: Restaurant Discovery — restaurants and reviews
- Idea 3: Online Store — products and orders

## 2. Choose a Project

**What is your application about?**
Online store for users who want to browse products and place orders.

**Who would use your application?**
For everyone who want to do shopping, like buy products online, and store owners who want to sell their products.

**What problem does your application solve, or what does it help users accomplish?**
It helps users browse and buy products easily from home, and helps the store owner manage products and orders in one platform or one place (matchmaking platform)

**What are three things users should be able to do in your application?**

- Browse products by category
- Add products to a cart and place an order
- View their previous orders

## 3. Brainstorm Your Data

### Your First Additional Schema: Product

- name — String
- description — String
- price — Number
- category — String 
- stock — Number
- imageUrl — String
- owner — ObjectId 

### Your Second Additional Schema: Review

- author — ObjectId (references User)
- rating — Number (1–5)
- comment — String

### Third Schema : Order

- items — Array 
- total — Number
- status — String 
- createdAt — Date
- customer — ObjectId 


## 4. Think About Your User Schema


**What additional information, if any, would you like to store about your users?**

- Username - String
- Password - string
- address — String
- phone — String
- A list of saved items - string

**Would your application benefit from different user roles?**

No. One type of user is enough.

**If yes, what would those roles be, and what could each role do?**


## 5. Think About Relationships

**Which of your schemas will be related to the User schema?**

Product and Order.

**Describe the relationship in a sentence.**

Each product belongs to the user who added it, and each order belongs to the customer who placed it.

## 6. Think About Functionality and Permissions

**Which model will have full CRUD functionality?**

Product.

**What actions should require a user to be signed in?**

- Adding, editing, or deleting a product
- Placing an order
- Viewing previous orders

## 7. Choose a Visual Theme

**Which style would suit your application?**

Modern 

**What colors would you like to use?**

blue, yellow , and white.
**Are there any websites or applications that inspire you?**

Amazon , Opensooq
## 8. Explore Stretch Goals

**Are there any additional features or APIs you would be interested in exploring?**

- A payment API

**How would these features benefit your application's users?**

1. As a user, I want to add my own products so that others can see and buy them.
2. As a user, I want to browse products by category so that I can find what I want to buy.
3. As a user, I want to place an order so that I can buy a product from another user.king About User Stories

