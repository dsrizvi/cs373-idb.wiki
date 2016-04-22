##Lessons leanred
###Design
Designing a clean, attractive, and easy to use website was difficult. We came to the final design by examining 50+ websites and templates. We prototyped 3 different designs before settling on the current one. We incorporated modern Flat design principles for the aesthetics, while also making sure to keep the site as usable as possible. The most challenging part of design was to ensure user-friendliness while also retaining crisp aesthetics.

##Frontend
We initially struggled with the frontend due to none of us having extensive experience in frontend development. Through the course of this project, we were each able to get some basic familiarity with frontend development. The team member who's primary responsibility was the frontend ended up developing fairly in-depth frontend skills. The most challenging part of the frontend was contextualizing the search terms.

##Database
We struggled with our choice of database, mostly because we weren't sure how to properly build and connect a Docker container running a database. We initially used MySQL, but switched to Postgres. The issue that we ran into was data persistence in the container. If we'd restart the Postgres container, all of the data written to the database would be deleted as the container shutdown; given our knowledge of docker, we hit this wall pretty hard. We'd have to repopulate the database every time. After throwing a couple hours at is, we figured out that we can store the data in a separate container as a volume and then import that volume into the Postgres container on startup. This way we were able to divorce the actual Postgres server from the data itself; it made it easy for us to test different builds without worrying about losing our data.

##Docker
Getting Docker up and running properly was one of the most challenging aspects of this project. Given none of us had used the tool before or had much familiarity with VM's and deployment systems, the learning curve was steep--the often sparse documentation didn't help there. After spending hours and hours on Docker, we were able to get everything up and running not only properly, but efficiently and elegantly.