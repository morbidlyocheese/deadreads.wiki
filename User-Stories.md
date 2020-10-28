### Login
---
As an unauthorized user, I want to be able to log into the website via a form so that I can access my private information.

### Questions:
---
- Will the user enter a username or an email in order to login?
	- User will login via a username or an email.
- What routes should we use for login?
	- User will login via ```/login``` route.
- Where should the user be redirected to after login?
	- User will be redirected to the ```/``` homepage.
- Will we allow OAuth authentication via a third party?
	- Not yet.
- What happens if the user doesn't exist yet?
	- Display message: ```Invalid login, please try again.```
- What happens if the user enters the wrong password?
	- Display message: ```Invalid login, please try again.```
- Should this story include allowing a user to reset their password?
	- Not yet.
- Should logging in use session-based or use token-based authentication?
	- We will use token-based authentication for now.

---

### Add a Book to shelf
---
As a **logged in user**, I want to be able to add a book to one of the default book shelves, or a shelf I make on my own, so that I can keep track of the books I am reading, have read, want to read, or etc.

### Add tags to a book
---
As a **logged in user**, I want to be able to add tags to a book, so that I customize and/or organize how they are displayed.

### Review a book
---
As a **logged in user**, I want to be able to review a book and give a star review(out of 5 stars), so that I can share my opinion about a book with other users, friends/followers. 

### User Profile Page
---
As a **logged in user**, I want to be able to view my profile page and other profile pages, so that I can view reviews, shelves and tags created by me.

### Search for users or books
---
As a **logged in user**, I want to be able to search for another user or a book, so that I may connect with other users, or be able to search for a book to add to a shelf.

### Book reviews list
---
As a **logged in user**, I want to be able to look at a list of reviews on a book, so that I may determine if I would like to read the book or add the book to a shelf.