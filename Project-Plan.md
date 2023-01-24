**Team Members:** Ryan Mercado, Grayson Drinkard, Erjian Gao, Josie Flemming, Chenxiao Wang

**Sprint Velocity:** 

**Collaboration Tools:** Github, Discord 

**Implementation Methodology:** Github Issues

**Project Features (User Management):** 
1. A sign-in area where users can sign in by providing their user name, userid and
password. If the user clicks on New User, display a pop-up that allows them to enter a
new userid and password.
   a. connected to database with list of users and passwords with API
2. An area where users can create new projects, by providing project name, description,
and projectID.
3. An area where users can choose to login to existing projects.
   a. Connected to database with list of all projects and their info
4. A database where you can save user information and project information.
   a. project info must show which users have access, the project is private to these
   b. Need to choose a database
5. An API to access information stored in the database.
   a. **Check** if username/password is valid
   b. **Create** a new user
6. Security features to encrypt the user id and password.
   a. Implement in-class encryption 

**Project Features (Resource Management):**
1. Database that has a list of total resources
   a. Stored total capacity
   b. Stored available units
   c. The non-available units must be tied to the project that checked them out
2. Front end always displays the resources 
3. API that allows for check-in/checkout
   a. Check-out (x units): Database must have x available units
   b. Check-in (x units): User's project must >= x units checked out