The Interface exposes some control features via JMX. All functionality is provided in the *API Management Interface* bean within the `com.buabook.api_interface` package.

Enabling JMX will allow you to connect to the application using [Java Mission Control](http://www.oracle.com/technetwork/java/javaseproducts/mission-control/java-mission-control-1998576.html) or similar application.

## JMX Features

* View current BuaBook login credentials (`user_id` and `token`)
* Enable / disable all API access (in case of emergencies)
* Force re-login to BuaBook API
* Request count of each supported command