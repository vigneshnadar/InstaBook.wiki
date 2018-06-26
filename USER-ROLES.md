Welcome to InstaBook : The ultimate search engine for books!!
Description: InstaBook allows you to search , bookmark and review and books and follow users as well

Pre-requisite:
As mentioned in the installation instructions WIKI Page
Insert the following users in mongo db

db.user.insert({'username': 'alice', 'password': 'alice','admin':false,'isauthor':false})
db.user.insert({'username': 'bob', 'password': 'bob','admin':false,'isauthor':false})
db.user.insert({'username': 'charlie', 'password': 'charlie','admin':false,'isauthor':true})
db.user.insert({'username': 'dan', 'password': 'dan','admin':false,'isauthor':false})
db.user.insert({'username': 'admin', 'password': 'admin','admin':true,'isauthor':false})

USER ROLE 1:
1. Click on login button on the top nav bar
2. Enter username and password as alice and alice
3. you will be navigated to profile page. 
Here you can do 4 things
a. Update your profile details
b. View your bookmarked books
c. View Following users 
d. View users who are following you
Currently other than profile all sections are empty.
Let us fill them up
4. Click on Home on top of navbar
You will be redirected to landing page.
You will find a list of books in Instabook
Scroll down and you will be able to view all InstaBook Users
Follow 'dan', 'bob' and 'charlie'
5. Click on profile page on top of navbar
   In the following section of profile page you can view dan bob and charlie
6. Now go to home and click on either search books or find more of any of the books
  You will be redirected to search page
  Search for 'Harry Potter'. A list of harry potter books will appear
  Click on any one of them. You will see details of the book.
  Click on Bookmark button. 
  Enter some text in review box and click on add review. You will see the reviews immediately.
  Now navigate to profile page you will see the bookmarked books
7. Click on logout






