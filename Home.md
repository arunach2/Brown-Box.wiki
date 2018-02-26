Welcome to the Brown-Box wiki!

The Brown-Box application is a simulation of what someone would undergo if they went to a Redbox kiosk. This is a server-side application. The application uses a MySQL database. I initially created an E-R diagram to brainstorm the business requirements, and then used some database normalization principals I have learned to create the database from the diagram.

The code right now is still tightly coupled. Lots of static methods that exists, that need to adjusted to instance methods in order to allow for easier setup of unit tests. Some more design pattern as well have to be implemented. I still fully comment the code. But I just wanted to paste a draft of what my code looks like so far. More updates will be coming soon.
