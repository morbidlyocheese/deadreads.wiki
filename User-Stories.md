### Add a Book to Bookcrypt
---
As a **logged in user**, I want to be able to add a book to one of the default bookcrypts, or a bookcrypt I make on my own, so that I can keep track of the books I am reading, have read, want to read, or etc.

#### Questions
- Will the user be able to add books to a crypt?
- Will the user be able to edit a Crypt?
- Will the user be able to create a Crypt?
- Will the user be able to delete a Crypt?

#### Acceptance Criteria
1. Given that I am a user and
	- **When** I'm on the ```/crypts``` route
	- **Then** There will be a "Delete Bookcrypt" button on only a bookcrypt I create which would delete the bookcrypt with all the contents, and an "Edit Bookcrypt" button on all all bookshelves.

2. Given that I am a user and 
	- **When** I'm on the ```/books/:id``` route
	- **Then** There will be a dropdown menu where I will be able to select a bookcrypt to add the book to.

3. Given that I am a user and
	- **When** I'm on the ```/crypts``` route
	- **Then** There will be a "Crypt Create" button where I will be brought to a new page ```/crypts/create``` to create my crypt.
	- **Then** Once I've clicked "Create Crypt" it will redirect me to the ```/crypts``` page.

4. Given that I am a user and
	- **When** I'm on the ```/crypts``` route
	- **Then** There will be an "Edit Crypt" button(only on user generated crypts), that would drop down an input field for me to change the name of the crypt.

### Add tags to a book
---
As a **logged in user**, I want to be able to add tags to a book, so that I customize and/or organize how they are displayed.

#### Questions
- Will the user be able to add tags to a book?
- Will the user be able to delete tags from a book?
- Will the user be able to see a lists of tags?
- Will the user be able to see a list of tags for a given book?

#### Acceptance Criteria
1. Given that I am a user and I want to add a tag to a book
	- **When** I'm on the ```/books/:id``` route
	- **Then** There will be a "Add a Tag" button under the book for me to add a new tag.

2. Given that I am a user and want to view a list of tags
	- **When** I'm on the ```/tags``` route
	- **Then** There will be a page of the most common tags at the top for me to look at.

3. Given that I am a user and want to click on a tag
	- **When** I'm on the ```/tags/:id``` route
	- **Then** There will be a page listing all of the books to the tag I have clicked.

4. Given that I am a user and I want to delete a tag
	- **When** I'm on the ```/books/:id``` route
	- **Then** There will be an "x" button on hover for me to click if I want to delete a tag I created on a book.

### Review a book
---
As a **logged in user**, I want to be able to review a book and give a star review(out of 5 stars), so that I can share my opinion about a book with other users, friends/followers. 

#### Questions
- Will the user be able to add a review to a book?
- Will the user be able to edit a review on a book?
- Will the user be able to delete a review on a book?
- Will the user be able to look at a list of reviews on a book?

#### Acceptance Criteria
1. Given that I am a user and I want to add a review to a book
	- **When** I'm on the ```/books/:id``` route
	- **Then** Then I can click "Write a Review" that will bring me to a new page where there will be a form for me to fillout a review for the book.

2. Given that I am a user and I want to edit a review I made on a book
	- **When** I'm on the ```/books/:id``` route
	- **Then** There will be an "Edit Review" button where I will be able to edit the review I had previously posted.

3. Given that I am a user and I want to delete a review I made on a book
	- **When** I'm on the ```books/:id``` route
	- **Then** There will be a "Delete Review" button that I will be able to click that will delete the review I had previously created.

4. Given that I am a user and I want to look at a list of reviews for a book
	- **When** I'm on the ```/books/:id``` route
	- **Then** There will be a list of reviews for the book I am currently looking at underneath the book's information.


### User Profile Page
---
As a **logged in user**, I want to be able to view my profile page and other profile pages, so that I can view reviews, shelves and tags created by me.

#### Questions
- Will the user be able to look at their own profile page?
- Will the user be able to look at other user profile pages?
- What information will be displayed on the user profile?

#### Acceptance Criteria
1. Given that I am a user and I want to look at my profile page
	- **When** I'm on any page and I click on my user icon
	- **Then** It will bring me to my profile page.

2. Given that I am a user and I want to look at another users profile
	- **When** I'm on the ```/books/:id``` route under the reviews portion of the page
	- **Then** Then I can click a person's profile picture and it will redirect me to that users page.

3. Given that I am a user and
	- **When** I'm on the ```/users/:id``` route
	- **Then** I would be able to see my birthday, username, name, gender, my bookcrypts links, and list of victims(followers).


### Search for users or books
---
As a **logged in user**, I want to be able to search for another user or a book, so that I may connect with other users, or be able to search for a book to add to a bookcrypt.

#### Questions
- Will the user be able to search for a book?
- Will the user be able to search for another user?

#### Acceptance Criteria
1. Given that I am a user and want to look for a book
	- **When** I'm on any page
	- **Then** There will be a "Searchbar" at the top of the page in the navbar where I can look for a book.

2. Given that I am a user and I want to look for another user
	- **When** I'm on any page
	- **Then** There will be a "Searchbar" at the top of the page in the navbar where I can look for another user.