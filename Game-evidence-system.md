## How to build
In root folder of project:
`mvn clean install`

## How to run
In root folder of project:
`mvn spring-boot:run`

## API description
All needed informations are in [swagger API](https://github.com/jtomekcz/gameevidence/blob/master/src/main/resources/api/game-evidence.yml)
All REST services needs basic authorization: 
* user: user
* password: user123 (is defined by placeholder in application.properties)

For testing of services can be used [SoapUi project](https://github.com/jtomekcz/gameevidence/blob/master/SoapUI/game-evidence-soapui-project.xml)

## Database
Is using H2 database. For create tables use scripts in [README.txt](https://github.com/jtomekcz/gameevidence/blob/master/README.txt)


