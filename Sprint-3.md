# Project Overview
https://courses.cs.colostate.edu/cs415/sprint-3/

## 1. Objectives
- Implement the specific use cases in the frontend using JavaScript and React.
- Implement test cases for the whole application.

The frontend communicates with the backend using http requests that are handled by the RestController implemented in P2. You are free to choose layout, theme, fonts, and color for the frontend. However, you are required to implement the frontend to support the following use cases.

## 2. Use cases
The use cases are enumerated below.

1. View company qualifications. (3 points)
2. View company employed worker. (3 points)
3. View company projects. (3 points)
4. View qualification details. (*Given a specific qualification, the details include description and workers that have that particular qualification.*) (4 points)
5. View worker details. (*Given a specific worker, the details include name, salary, current workload value, projects they are assigned to, and their qualifications.*) (4 points)
6. View project details. (*Given a specific project, the details include name, size, status, assigned employees, required qualifications, and missing qualifications. Missing qualifications can be visualized by color coding the required qualifications: e.g., red = missing, green = satisfied.*) (4 points)
7. Create new qualification. (*This new qualification should become visible via use case 1.*) (3 points)
8. Create new worker. (*This new worker should become visible via use case 2.*) (5 points)
9. Create new project. (*This new project should become visible via use case 3.*) (5 points)
10. Assign worker. (4 points)
11. Unassign worker. (4 points)
12. Start project. (4 points)
13. Finish project. (4 points)

You should test each of these use cases. Moreover, you should create sample workflows that incorporate these use cases. For example:Create a new project with a few required qualifications. Assign a few workers. Start the project. Unassign workers. The project should now be in the suspended state. Assign workers. Start the project. Finish the project.

## 3. Analyzing, Coding, and Testing
Describe each use case separately before you implement them. Use a consistent format, which could be a 2-column Actor-Action vs System Response table or a single column table that shows what steps an actor takes and what is the system response. Show alternative courses of action.

From these use cases, derive test scenarios for (1) testing individual use cases, and (2) workflows composed of these use cases. You can use numbered lists with tables or paragraphs showing the test scenarios.