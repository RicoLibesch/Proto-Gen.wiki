# Frontend

# Backend

## Documentation

All available endpoints, necessary payloads and responses can be found in the [Swagger API Documentation](https://app.swaggerhub.com/apis-docs/ProtoGen/Backend/1.0.0).

## Technologies and programming languages used

The backend is a Node.js application using the Express Framework.

The code for the backend is written in TypeScript, a superset of JavaScript.

The backend runs in a Docker container, check out the [Contribution Guide](https://git.thm.de/jayt30/proto-gen/-/wikis/Contribution-Guide) for further reference.

## Folder structure

```
  ├───📂dist               Contains the compiled JavaScript files after the build process.
├───📂src                Contains the source code for the backend.
│   ├───📂config         Contains configuration files for the application (e.g. database or email configuration).
│   ├───📂controllers    Contains the logic to process requests and send responses.
│   ├───📂middleware     Contains authentication and authorization checks.
│   ├───📂models         Contains the data models/schemas.
│   ├───📂routes         Contains the route defintions for the application.
│   ├───📂services       Contains calls to other services, e.g. database queries or mail dispatch.
│   └───📜index.ts       The starting point of the application.
│───📂__test__           Contains the Unit Tests.
│───📜.dockerignore      Specifies patterns to exclude from the Docker build context.
│───📜Dockerfile         Contains instructions for building a Docker image.
│───📜jest.config.js     Contains the configuration for the jest testing framework.
│───📜package.json       The manifest file for the Node.js project.
└───📜tconfig.json       The configuration file for TypeScript.
```

## Libraries
| Name | Function |
|------|----------|
| [activedirectory2](https://www.npmjs.com/package/activedirectory2) | Used to authenticate users using their THM credentials |
| [cors](https://www.npmjs.com/package/cors) | Used to allow Cross-Origin Resource Sharing (CORS) |
| [dotenv](https://www.npmjs.com/package/dotenv) | Used to load environment variables from the `.env` file |
| [express](https://www.npmjs.com/package/express) | Framework for Node.js |
| [handlebars](https://www.npmjs.com/package/handlebars) | Used to fill predefined variables in the email templates |
| [jsonwebtoken](https://www.npmjs.com/package/jsonwebtoken) | Used to authenticate users and generate an access token |
| [marked](https://www.npmjs.com/package/marked) | Used to convert the protocol content from markdown to html in the mail body |
| [nodemailer](https://www.npmjs.com/package/nodemailer) | Used to send mails when a new protocol is created |
| [pg](https://www.npmjs.com/package/pg) | Database client for Node.js |
| [typedoc](https://www.npmjs.com/package/typedoc) | Used to generate a documentation for the source code |

## Scripts
| Name | Function |
|------|----------|
| build | Compiles the TypeScript source files to JavaScript files in the `dist` folder |
| start | Starts the application in production mode |
| dev | Starts the application in development mode |
| test/ci | Starts the jest testing framework for a CI environment |
| test | Starts the jest testing framework |
| doc | Generates the code documentation |
| coverage | Starts the jest testing framework and displays the code coverage |

# Database

The database is a PostgreSQL database, running in a Docker container and stores the data persistent on a named volume `protogen_postgres`.

## ER Diagram

![image](https://git.thm.de/jayt30/proto-gen/-/wikis/uploads/6199e06d8d715a8e5c806bd95bce4f25/image.png)  

## Entities

#### `attendance_categories`

* Contains the names for the attendance_categories set in the administration panel and displayed when a new procol create session is started.

#### `legals`

* Contains the content for the `Impressum` and `Datenschutz` page.

#### `logo`

* Contains the header logo stored as a base64-decoded image.

#### `mail_dispatch_settings`

* Indicates whether emails should be sent or not.

#### `mail_receiver`

* Contains all email adresses, that should receive an email, if a new procol is created.

#### `mail_templates`

* Contains the template for email subject and body.

#### `protocol_attendances`

* Contains the names of all attendees for each protocol.

#### `protocol_topics`

* Contains the names of all topics for each protocol.

#### `protocol_type`

* Contains the different protocol types and their template.

#### `protocols`

* Contains the protocols.

#### `roles`

* Contains the available roles for an user `Administrator` and `Recorder`.

#### `session`

* Indicates whether a protocol session is currently running or not.

#### `session_attendees`

* Contains the names of all people attending this protocol session.

#### `socials`

* Contain all social links.

#### `user_roles`

* Contains the roles of all users.

#### `users`

* Contains all users, that have logged into the application at least once.