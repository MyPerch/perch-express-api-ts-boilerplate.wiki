# Perch Technical Interview

The technical interview involves creating a basic web app to manage a list of tasks. This web app will be composed of a simple ExpressJS API and an Angular app. The exercise can be done as take-home exercise or done in-person at the time of the interview (your choice).

Starter repos are available for both to cut down on project setup time and we recommend using them:

* [perch-express-api-ts-boilerplate](https://github.com/MyPerch/perch-express-api-ts-boilerplate)
* [perch-angular-boilerplate](https://github.com/MyPerch/perch-angular-boilerplate)

Each repo has instructions on how to get started. 

---

## Technical Challenge Overview

In this exercise, we will be creating both the frontend and backend of a Task list. The requirements are as follows:

### Frontend Angular App

* Create a new Angular app or use [perch-angular-boilerplate](https://github.com/MyPerch/perch-angular-boilerplate) as a starting point
* Develop a user interface that allows a user to:
	* Add new Tasks with a title and description
	* View a list of Tasks
	* Mark Tasks as completed or incomplete
	* Delete Tasks from the Task list
* Use Angular components, services, and directives as neccessary

### Backend ExpressJS API

* Create a new ExpressJS API in TypeScript or use [perch-express-api-ts-boilerplate](https://github.com/MyPerch/perch-express-api-ts-boilerplate) as a starting point
* Develop a RESTFUL API with the following endpoints:
	* `POST /tasks` - Create new Tasks
	* `GET /tasks` - Retrieve a list of Tasks
	* `PATCH /tasks/:id` - Update the status of a Task (complete or incomplete)
	* `DELETE /tasks/:id` - Delete a Task
* Using a Postgres database is ideal (boilerplate already includes it) but an in-memory object will be fine as well (e.g. Array, Object).
* Implement proper error handling and input validation for the API endpoints

Overall the exercise should take about 2 hours. If you decide to do it as a take-home exercise before the in-person meeting, then we will review what you have built during the meeting.

Best of luck and happy coding~