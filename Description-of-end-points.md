* /api/users     
                         
**Description**: New user creation.  
**Method**: POST    
**Input parameters**: firstname, lastname, email, username, password, password_confirmation. Username and email needs to be unique.   
**Output**: Message "User created."  

* /api/users/:id

**Description**: Update of user info except password.  
**Method**: PUT  
**Input parameters**: id, firstname, lastname, email, username. Username and email needs to be unique.    
**Output**: Message "User successfully updated."  

* /api/users/:id/change_password

**Description**: Change password.  
**Method**: PUT  
**Input parameters**: id, old_password, password, password_confirmation    
**Output**: Message "Password successfully changed."  

* /api/users/:id

**Description**: User can deactivate account. IS_ACTIVE field will be set on FALSE.  
**Method**: DELETE  
**Input parameters**: id  
**Output**: Message "You are deactivated."  

* /api/projects/:project_id/members

**Description**: Get all members on specified project.  
**Method**: GET  
**Input parameters**: project_id  
**Output**: JSON representation  
{
    "document": {
        "users": [
            {
                "id": ?,
                "lastname": ?,
                "email": ?,
                "firstname": ?,
                "username": ?,
                "is_active": ?
            }
        ]
    },
    "status": {
        "message": ?,
        "exception_message": ?,
        "stacktrace": ?
    }
}  

* /api/projects/:project_id/members

**Description**: Add new member on specified project.  
**Method**: POST  
**Input parameters**: project_id, id  (user_id)
**Output**: Message "Member added."  

* /api/projects/:project_id/members/search

**Description**: Search available users (not-members on specified project) by username. Client sends keyword and sever return all users whose username contains keyword.
**Method**: GET  
**Input parameters**: project_id, keyword  
**Output**: JSON representation
{
    "document": {
        "users": [
            {
                "id": ?,
                "lastname": ?,
                "email": ?,
                "firstname": ?,
                "username": ?,
                "is_active": ?
            }
        ]
    },
    "status": {
        "message": ?,
        "exception_message": ?,
        "stacktrace": ?
    }
}  

* /api/projects/:project_id/members/:id

**Description**: Remove member from specified project.  
**Method**: DELETE  
**Input parameters**: project_id, id  
**Output**: Message "Member deleted."

* /api/dashboard

**Description**: Get all dashboard data for current user. Dashboard contains all notifications (adjusted representation) and assigned projects for user.  
**Method**: GET   
**Input parameters**: NONE  
**Output**: JSON representation  
{
    "document": {
        "dashboard": {
            "content": [
                {
                    "project": ?,
                    "content": ?,
                    "url": ?
                }
            ],
            "projects": [
                ?
            ]
        }
    },
    "status": {
        "message": ?,
        "exception_message": ?,
        "stacktrace": ?
    }
}

* api/tickets/:ticket_id/comments

**Description**: List all comment that are connected to specific ticket  
**Method**: GET
**Input parameters**: ticket_id
 **Output**: JSON representation
{ "document": { "comments": [  {"id": ?, "user_id": ?,  "ticket_id": ?, "content": "?",
   "created_at": "?","updated_at": "?" }]}, "status": { "message": "?", "exception_message": ?,  "stacktrace": ? }}
