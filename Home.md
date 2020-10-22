Welcome to the AspNetCore-WebApi-CleanArchitecture wiki!

# Clean Architecture

In a three layered architecture (User Interface; Business Logic; Data Access Layer) each layer has it's responsibility.
The UI-Layer handles user requests and interacts with the business layer. The Business-Layer contains business logic to
calculate/process/handle domain specific logic/use-cases and only interacts with the Data Access Layer. The DAL implements
access to database/storage and provides related data via an interface.

Clean architecture in the year 2020 has an important advantage to traditional layered architecture. The compile-time dependency
on layerd architecture strictly goes from UI -> BL -> DAL. This means, the business layer depends on the data access implementation.
By using dependency inversion principle, you will end up in clean architecture (onion architecture).
The business logic and domain model are put to the center of the application, whereas data access implementation (infrastructure)
depends on the application core.
To reach this infrastructure/data access interfaces are defined in the application core, which are then implemented in the infrastructure layer.

![clean architecture](https://github.com/AndiHahn/AspNetCore-WebApi-CleanArchitecture/blob/main/doc/CleanArchitecture.png)

![project dependency diagram](https://github.com/AndiHahn/AspNetCore-WebApi-CleanArchitecture/blob/main/doc/DependencyDiagram.png)

