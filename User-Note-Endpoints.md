# **User Note Endpoints**

User Notes Endpoints is provided to perform different http operations (POST, PUT, DELETE, GET). The Bearer Token needs to be passed which was obtained as response after successful authentication.

Following are components that are implemented to provide the secure operations on user notes.

1. UserNoteEndPoint
2. DatabaseUserNoteService
3. UserNoteRepository

**UserNoteEndPoint**

UserNoteEndPoint provides a secure endpoint for POST, PUT, DELETE & GET Operations. 

To Get the all the notes for the logged in user by invoking the api/usernotes login GET endpoint.

**To Get the all the notes for the logged in user:  api/usernotes GET endpoint**
'
**CURL**

`curl -X GET -H "X-Authorization: Bearer eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJya2FtaEBnbWFpbC5jb20iLCJpc3MiOiJnb3RwcmludC5jb20iLCJpYXQiOjE0OTEzMTc5NTUsImV4cCI6MTQ5MTMyMTU1NX0.KaJJg5bRSnI68T2w7_nkhzxEgsfwkNoMRvSvbHAk2HU0VtCjX_0xso-Dn0mvK4_ORkHmc96kq_o89Iosw-lZFg" -H "Cache-Control: no-cache" http://localhost:9966/api/usernotes`

**CREATE :  api/usernotes POST Endpoint**

**CURL**

`curl -X POST -H "X-Authorization: Bearer eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJya2FtaEBnbWFpbC5jb20iLCJpc3MiOiJnb3RwcmludC5jb20iLCJpYXQiOjE0OTEzMTc5NTUsImV4cCI6MTQ5MTMyMTU1NX0.KaJJg5bRSnI68T2w7_nkhzxEgsfwkNoMRvSvbHAk2HU0VtCjX_0xso-Dn0mvK4_ORkHmc96kq_o89Iosw-lZFg" -H "Content-Type: application/json" -d "{ """id""": null, """title""": """Sample User Note""", """note""": """This is Simple User Note Crud Application to test POST """, """createDate """: """2017-04-04""", """updateDate """: null }" http://localhost:9966/api/usernotes`

**GET BY ID : /api/usernotes/{id}, (need to pass noteid as param)**

**CURL**

`curl -X GET -H "X-Authorization: Bearer eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJya2FtaEBnbWFpbC5jb20iLCJpc3MiOiJnb3RwcmludC5jb20iLCJpYXQiOjE0OTEzMTc5NTUsImV4cCI6MTQ5MTMyMTU1NX0.KaJJg5bRSnI68T2w7_nkhzxEgsfwkNoMRvSvbHAk2HU0VtCjX_0xso-Dn0mvK4_ORkHmc96kq_o89Iosw-lZFg" -H "Cache-Control: no-cache" http://localhost:9966/api/usernotes/2`

**UPDATE : api/usernotes PUT Endpoint**

**CURL**

`curl -X PUT -H "X-Authorization: Bearer eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJya2FtaEBnbWFpbC5jb20iLCJpc3MiOiJnb3RwcmludC5jb20iLCJpYXQiOjE0OTEzMTc5NTUsImV4cCI6MTQ5MTMyMTU1NX0.KaJJg5bRSnI68T2w7_nkhzxEgsfwkNoMRvSvbHAk2HU0VtCjX_0xso-Dn0mvK4_ORkHmc96kq_o89Iosw-lZFg" -H "Content-Type: application/json" -d "{ """id""": 2, """title""": """Sample User Note""", """note""": """This is Sample User Note Crud Application to test PUT """, """createDate""": """2017-04-04""", """updateDate""": null }" http://localhost:9966/api/usernotes`

**DELETE A NOTE: /api/usernotes/{id} DELTE Endpoint**

**CURL**

`curl -X DELETE -H "X-Authorization: Bearer eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJya2FtaEBnbWFpbC5jb20iLCJpc3MiOiJnb3RwcmludC5jb20iLCJpYXQiOjE0OTEzMTc5NTUsImV4cCI6MTQ5MTMyMTU1NX0.KaJJg5bRSnI68T2w7_nkhzxEgsfwkNoMRvSvbHAk2HU0VtCjX_0xso-Dn0mvK4_ORkHmc96kq_o89Iosw-lZFg" -H "Cache-Control: no-cache" http://localhost:9966/api/usernotes/2`


**DatabaseUserNoteService**

Service Method implementation to perform the business logic

**UserNoteRepository**

UserNoteRepository performs all the crud operations 