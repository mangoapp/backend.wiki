###Login & Authentication

| URI      |      Action  |  Body  | Result  | Response |
|----------|--------------|--------|--------|-------|
| /v1/auth |  Post        |  email, password |Logs in user|JWT Auth Token|
| /v1/users | Post        |   firstname,lastname,email,password|Creates new user|Auth Token|
| /v1/passwordResetRequest| Post        |   email | Emails password reset token|"success", or error message|
| /v1/passwordResetResponse| Post        |   email,token,password|Updates user email given | "success", or error message|

Note that all API calls outside of the authentication section must have the Auth token provided as a url parameter named "token". The Auth token is returned on a successful login request. 

###Course Management
| URI      |      Action  |  Body  | Result  | Response |
|----------|--------------|--------|--------|-------|
| /v1/courses| Post        |   name,sectionName| Creates new course and section with the names given|"success", or error message|
