# Scraping Data
We used the AngelList API as well as an opensource Python wrapper of that API in order to acquire our data. The Angellist API has endpoints for each of our key objects, Founders, Startups, and Cities, but we had to establish the relationships ourselves, a task that Python wrapper, as well as SQLAlchemy helped with greatly.

## [AngelList API Python Wrapper](https://github.com/bugra/angel-list)
Angel is an MIT Licensed Python library to access API of Angellist. It currently supports Python 2.7 and in development. It does not use any external libraries and has extensive test coverage. We implemented the AngelAPI wrapper to allow us ease of access into the AngelList API. It improved our ability to effectively scrape data. Here's an example of a call to the wrapper:
```
In[1]
angel.get_jobs()
Out[1]:
{u'jobs': [{u'angellist_url': u'https://angel.co/jobs?startup_id=357384',
   u'created_at': u'2014-06-14T22:34:48Z',
   u'currency_code': u'USD',
   u'equity_cliff': u'1.0',
   u'equity_max': u'3.0',
   u'equity_min': u'1.0',
   u'equity_vest': u'4.0',
   u'id': 31006,
   ...
}
```
# General

## [Apiary](https://apiary.io/)
Apiary is a collaboration tool where project teams can work together to quickly design, prototype, document and test APIs. We used the tool to document the AngelList API, which is the primary source of our data.

## [Slack](https://slack.com/)
Slack is a project collaboration tool. It allows project teams to organize conversations on public and private channels, share files with the rest of their team, and can connect to other collaboration tools (Github, Apiary, etc...) to form a hub of notifications for all different tools. We used Slack as the host of all of our collaboration for this project.

## [Github](https://github.com/)
GitHub is a web-based Git repository hosting service. It offers all of the distributed revision control and source code management functionality of Git as well as adding its own features. Unlike Git, which is strictly a command-line tool, GitHub provides a Web-based graphical interface and desktop as well as mobile integration. It also provides access control and several collaboration features such as bug tracking, feature requests, task management, and wikis for every project. Our group managed our project's backend and database files through Github.

## [TravisCI](https://travis-ci.com/)
Travis CI is a FOSS, hosted, distributed continuous integration service used to build and test software projects hosted at GitHub. It allowed our group to maintain up to date builds of our project, and to ensure that it remained functional with each addition of new code.

## [yUML](http://yuml.me/)
yUML is an online tool for creating and publishing simple UML diagrams. It allows for the free and easy drawing of diagrams, which you can then embed in media, post in forums, or use directly in personal projects. We used it to create a diagram that represented the relational model of the database used in our application.

## [Namecheap](https://www.namecheap.com/)
Namecheap is a domain registrar and web hosting service that has over 3 million domain names under management. We used it to register our domain name, series-z.org

## [Sublime Text](https://www.sublimetext.com/)
Sublime Text is a sophisticated text editor for code, markup and prose. Sublime Text allows for the rapid development and refactoring of code. With powerful open source plugins, Sublime is able to extend its functionality to be able to do a wide host of development tasks. We used Sublime Text as our editor.

# Front End

## [Bootstrap](http://getbootstrap.com/) 
Bootstrap is a free and open-source collection of tools for creating websites and web applications. It contains HTML- and CSS-based design templates for typography, forms, buttons, navigation and other interface components, as well as optional JavaScript extensions. It aims to ease the development of dynamic websites and web applications. This tool allowed us to present our data, along with additional embedded media, in an organized and aesthetically pleasing way.

## [jQuery](http://jquery.com)
jQuery is a fast, small, and feature-rich JavaScript library. It makes things like HTML document traversal and manipulation, event handling, animation, and Ajax much simpler with an easy-to-use API that works across a multitude of browsers. With a combination of versatility and extensibility, jQuery has changed the way that millions of people write JavaScript. 


# Back End
## [Vim](http://www.vim.org/about.php) 
is a highly configurable text editor built to enable efficient text editing. It is an improved version of the vi editor distributed with most UNIX systems.Vim is often called a "programmer's editor," and so useful for programming that many consider it an entire IDE. It's not just for programmers, though. Vim is perfect for all kinds of text editing, from composing email to editing configuration files. We used Vim for the creation and editing of much of our code base.

## [SQLAlchemy](http://www.sqlalchemy.org/)
SQLAlchemy is the Python SQL toolkit and Object Relational Mapper that gives application developers the full power and flexibility of SQL. It provides a full suite of well known enterprise-level persistence patterns, designed for efficient and high-performing database access, adapted into a simple and Pythonic domain language. We used it to populate and manage our database.

## [Python](https://www.python.org/)
Python is a widely used high-level, general-purpose, interpreted, dynamic programming language. Its design philosophy emphasizes code readability, and its syntax allows programmers to express concepts in fewer lines of code than would be possible in languages such as C++ or Java. The language provides constructs intended to enable clear programs on both a small and large scale. It is the primary language used in our backend, and was additionally used in unit tests.

## [Flask](http://flask.pocoo.org/)
Flask is a microframework for Python based on Werkzeug and Jinja2.  It's intended for getting started very quickly and was developed with best intentions in mind.

## [SQLite](https://www.sqlite.org/docs.html)
SQLite is an in-process library that implements a self-contained, serverless, zero-configuration, transactional SQL database engine. SQLite paired with Flask can be used to open database connections on demand and close at the end of the request. By creating an active application context you can use SQLite to connect to the database, query, specify a schema and terminate the connection when finished. We use SQLite to create a database and test our scraper.

##[PostgreSQL](http://www.postgresql.org/)
PostgreSQL is a powerful, open source object-relational database system. PostgresQL architecture is reliable and has a proven reputation for data integrity and correctness. An enterprise class database, PostgreSQL provides features such as multi-version concurrency control, tablespaces, asynchronous replication, nested transactions (save points), write ahead logging for fault tolerance, among many others. It's high scalability and ability to manage large quantities of data is what makes it useful for our project.

# Infrastructure 

## [Rackspace](https://www.rackspace.com/en-us)
Rackspace is a cloud based company that hosts various applications, including our own, on their platform. 

## [Carina](https://getcarina.com/)
Carina provides a no infrastructure hosted container environment, where users no longer worry about building, managing, and updating their container environment. Carina is a hosted service that helps deploying dockers to production servers with static IP addresses using Docker Compose and Docker Swarm.

## [Docker](https://www.docker.com)
Docker containers wrap up a piece of software in a complete filesystem that contains everything it needs to run including code, runtime, system tools, system libraries. Basically, anything you can install on a server. This guarantees that it will always run the same, regardless of the environment it is running in.

## [Docker Compose](https://docs.docker.com/compose/overview/)
Compose is a tool for defining and running multi-container Docker applications. With Compose, you use a Compose file to configure your application’s services. Then, using a single command, you create and start all the services from your configuration. Compose is great for development, testing, and staging environments, as well as CI workflows.

## [Docker Swarm](https://docs.docker.com/swarm/)
Docker Swarm is native clustering for Docker. It turns a pool of Docker hosts into a single, virtual Docker host. Because Docker Swarm serves the standard Docker API, any tool that already communicates with a Docker daemon can use Swarm to transparently scale to multiple hosts. Like other Docker projects, Docker Swarm follows the “swap, plug, and play” principle. As initial development settles, an API will develop to enable pluggable backends.

## [Docker Machine](https://docs.docker.com/machine/overview/)
Docker Machine is a tool that lets you install Docker Engine on virtual hosts, and manage the hosts with docker-machine commands. You can use Machine to create Docker hosts on your local Mac or Windows box, on your company network, in your data center, or on cloud providers like AWS or Digital Ocean. Overall, you can use Docker Machine to:
1. Install and run Docker on Mac or Windows
2. Provision and manage multiple remote Docker hosts
3. Provision Swarm clusters