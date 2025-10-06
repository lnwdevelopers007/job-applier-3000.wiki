# Jobs

|Type|Endpoint|Description|
|-|-|-|
|GET|/jobs|Retrieve all jobs|
|GET|/jobs/query?params|Query jobs|
|POST|/jobs|Create a job posting|
|PUT|/jobs/:id|Update a job posting|
|DELETE|/jobs/:id|Delete a job posting|

Query params for /jobs/query
1. title
2. company
3. location
4. minSalary
5. maxSalary

# Job Application

|Type|Endpoint|Description|
|-|-|-|
|GET|/apply/query?params|Query jobs|
|POST|/apply|Create a job posting|
|PUT|/apply/:id|Update a job posting|
|DELETE|/apply/:id|Delete a job posting|

# OAuth

|Type|Endpoint|Description|
|-|-|-|
|GET|/auth/:provider|Login|
|GET|/auth/:provider/callback|Callback function for OAuth (will redirect to the frontend|
|GET|/auth/:provider/logout|Log out|
|GET|/auth/user|Fetch user information from cookie (for front-end use after oauth callback)|


# Files
|Type|Endpoint|Description|
|-|-|-|
|POST|/files/upload|Upload file|
|GET|/files/download/:id|Download file|
|GET|/files/user/:userId|List user's files|
|DELETE |/files/:id| Delete file|