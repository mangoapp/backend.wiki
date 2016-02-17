###Login & Authentication

| URI      |      Action  |  Body  | Result  | Response |
|----------|--------------|--------|--------|-------|
| /v1/auth |  Post        |  email, password |Logs in user|JWT Auth Token|
| /v1/users | Post        |   firstname,lastname,email,password|Creates new user|JWT Auth Token|