# Jobs

|Type|Endpoint|Description|
|-|-|-|
|GET|/jobs|Retrieve all jobs|
|GET|/jobs/query?params|Query jobs|
|POST|/jobs|Create a job posting|
|PUT|/jobs/:id|Update a job posting|
|DELETE|/jobs/:id|Delete a job posting|

**Query params for /jobs/query:**
title, companyID, location, minSalary, maxSalary, workType, workArrangement, latest, sort

# Job Application

|Type|Endpoint|Description|
|-|-|-|
|GET|/apply/query?params|Query jobs|
|POST|/apply|Create a job posting|
|PUT|/apply/:id|Update a job posting|
|DELETE|/apply/:id|Delete a job posting|

**Query params for /apply/query:**
applicantID, jobID, companyID, status

# Users

|Type|Endpoint|Description|
|-|-|-|
|GET|/users|Retrieve all users|
|GET|/users/query?params|Query users by filters|
|POST|/users|Create a new user|
|PUT|/users/:id|Update user information|
|DELETE|/users/:id|Delete a user|
|GET|/users/:id|Retrieve a specific user by ID|

**Query params for /users/query:**
id, role

# Files

|Type|Endpoint|Description|
|-|-|-|
|POST|/files/upload|Upload file|
|GET|/files/download/:id|Download file|
|GET|/files/user/:userId|List user's files|
|DELETE |/files/:id| Delete file|

# OAuth / Authentication

|Type|Endpoint|Description|
|-|-|-|
|GET|/auth/:provider|Login|
|GET|/auth/:provider/callback|Callback function for OAuth (will redirect to the frontend|
|GET|/auth/:provider/logout|Log out|
|GET|/auth/me|Fetch user information from cookie (for front-end use after oauth callback)|

# System

|Type|Endpoint|Description|
|-|-|-|
|GET|/health|Check server health status|
|GET|/swagger/*any|Swagger documentation viewer|
