# Python Backend
## Language Server

This is where all the parsing of news articles will take place.
The backend server receives API requests, with a url parameter.
It then fetches the news article at the given url, and returns a summarized version.

Server address: 104.236.202.255

Backend is located under `/informe/backend`


### Starting the server
Set the file flask should start from (already done)
`export FLASK_APP=/api/server.py`

Start the server
`flask run --host=0.0.0.0`