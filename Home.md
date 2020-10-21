Welcome to the AspNetCore-WebApi-CleanArchitecture wiki!

# Clean Architecture

In a three layered architecture (User Interface; Business Logic; Data Access Layer) each layer has it's responsibility.
The UI-Layer handles user requests and interacts with the business layer. The Business-Layer contains business logic to
calculate/process/handle domain specific logic/user-cases and only interacts with the Data Access Layer. The DAL implements
access to database/storage and provides related data via an interface.
The compile-time dependency strictly goes from UI -> BL -> DAL.

Clean architecture in the year 2020 has an important advantage to traditional layered architecture.

to be continued soon...


![clean architecture](https://github.com/AndiHahn/AspNetCore-WebApi-CleanArchitecture/blob/main/doc/CleanArchitecture.png)