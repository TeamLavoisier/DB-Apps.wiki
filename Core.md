On very low level, the whole application will be controlled by one layer, which will be the glue between all other layers, hereinafter called **core**. 

The core will consist of 4 main structures:
- A **Framework** that easily gives opportunity to the developer to implement new things on the top of the core (e.g. new Services, new Entities...)
- An **ORM** that allows Code First approach 
- A **REST** layer that allows access to the resources
- An **importer** for various types of databases

Once each of the components are done, they will be well documented on child pages.