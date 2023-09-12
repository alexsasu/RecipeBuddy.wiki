## Unit testing

Implemented unit tests which cover the web layer. 

Most tests verify if protected endpoints are indeed protected against unregistered users and if the controllers behave accordingly:
* All required objects are returned
* Maintain integrity of returned objects
* Exceptions are treated when needed

### Results after tests run:

![image](https://user-images.githubusercontent.com/68233994/215845798-a51f5a92-2035-4f96-9f91-dfad395af499.png)

## Addressed security concerns
* Protected endpoints are not available to guest users
* User passwords are adequately salted, hashed, and then stored into our PostgreSQL local database

## Environments covered
* As for now, we own only a development environment, along with a local database
* We do not have a production environment, so we do not have a server set up

## Relevant metrics
Below is presented the time needed, on average, for each request to complete its task:
| Request  | Response Time (ms) |
| :-------------: | :-------------: |
| /course/{courseId} | 12 |
| /course/courses | 12 |
| /course/courses/mentor/{username} | 12 |
| /course/create/{mentorId} | 10 |
| /course/delete/{courseId} | 12 |
| /course/update/{courseId} | 12 |
| /recipe/create/{userId} | 21 |
| /recipe/delete/{recipeId} | 10 |
| /recipe/recipes | 50 |
| /recipe/{recipeId} | 12 |
| /recipe/update/{recipeId} | 12 |
| /recipes/user/{username} | 50 |
| /security/login | 110 |
| /security/register | 110 |
| /subscriptions/all/{username} | 10 |
| /subscriptions/subscribe/{userId}/{courseId} | 10 |
| /subscriptions/{subscriptionId} | 8 |
| /subscriptions/unsubscribe/{userId}/{subscriptionId} | 10 |
| /user/delete/{id} | 15 |
| /user/id/{id} | 10 |
| /user/name/{username} | 12 |
| /user/update/{id} | 11  |
| **Total Average Response Time** | **24.136** |
* Without a production environment, there are no limitations on the number of requests per day