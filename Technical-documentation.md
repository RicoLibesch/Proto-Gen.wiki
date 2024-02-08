# Containerization

This project uses Docker to containerize the different services needed to run ProtoGen. There are two different docker-compose files for development and productive use.

## docker-compose.prod.yml

This file is used for the production environment and the deployment of the application.

It contains the `NextJs frontend`, the `NodeJs backend` and the `postgreSQL database`.

## docker-compose.yml

This file is used for local development and testing.

It contains the same services as the production file, but the backend is started using `nodemon` to enable changes to the running container.

Additionally a local ldap server and a pgadmin instance is started and the database port is exposed to enable database management tools to access the database.

# Frontend

## Technologies and programming languages used

The frontend uses NextJs, which is a modern React Framework. It can be easily configured to also use TypeScript and TailwindCSS. TypeScript enables us to write type safe JavaScript and TailwindCSS is a lightweight CSS library that makes it easy to write reusable and efficient stylings.

The frontend runs in a Docker container, check out the [Contribution Guide](https://git.thm.de/jayt30/proto-gen/-/wikis/Contribution-Guide) for further reference.

## Folder structure

```
├── 📂components		- contains reusable components
│   ├── 📜AdminHeader.tsx	
│   ├── 📜Attendance.tsx	
│   ├── 📜ProtocolContainer.tsx
│   ├── 📜Protocol.ts
│   ├── 📜SocialLinks.tsx
│   ├── 📜StringList.tsx
│   └── 📜UserIcon.tsx
├── 📂pages			- contains every page on the website the corresponding route to the page is always /{foldername}/../index.tsx -> /foldername/../
│   ├── 📂admin		        - contains sub pages for the admin panel
│   │   ├── 📂email
│   │   ├── 📂legals
│   │   ├── 📂logo
│   │   ├── 📂others
│   │   ├── 📂roles
│   │   ├── 📂template
│   │   └── 📂index.tsx
│   ├── 📂datenschutz
│   ├── 📂enter
│   ├── 📂impressum
│   ├── 📂login
│   ├── 📂new
│   ├── 📂protocols
│   ├── 📜_app.tsx
│   ├── 📜_document.tsx
│   ├── 📜_error.tsx
│   ├── 📜Footer.tsx
│   ├── 📜Header.tsx
│   ├── 📜index.tsx
│   └── 📜Layout.tsx
├── 📂public			- public resources that are served by the frontend, like the logo
├── 📂styles			- global stylings .css
├── 📂utils			- utils that are used all over the app, like API.ts for backend communication
├── 📜Dockerfile
├── 📜next.config.js
├── 📜next-env.d.ts
├── 📜package.json
├── 📜package-lock.json
├── 📜postcss.config.js
├── 📜tailwind.config.ts	- contains custom defined tailwind variables like our color pallet
└── 📜tsconfig.json
```

## Libraries

| Name | Function |
|------|----------|
| [zustand](https://www.npmjs.com/package/zustand) | Used as a state management library |
| [react-toastify](https://www.npmjs.com/package/react-toastify) | Used to display toast messages whenever the user interacts with the app and needs feedback |
| [react-markdown](https://www.npmjs.com/package/react-markdown) | Used to render a markdown string as html |
| [jsPDF](https://www.npmjs.com/package/jspdf) | Used to render Markdown as a PDF |
| [@mui/icons-material](https://www.npmjs.com/package/@mui/icons-material) | Library for React material icons. Used to Display material icons all over the app |
| [react-codemirror](https://www.npmjs.com/package/react-codemirror) | react wrapper for codemirror. Is used as a HTML editor for the mail templates. |
| [react-md-editor](https://www.npmjs.com/package/react-md-editor) | react library for a full on WYSIWYG Markdown editor. Used for writing the protocol |

## Scripts

| Name | Function |
|------|----------|
| build | Compiles the React Components and creates a Build that can be served with the start command |
| start | Starts the latest build |
| dev | Starts the application in development mode |
| e2e | runs all frontend tests |
| lint | Lints the entire project |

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

![image](uploads/b10a3dd50ee85ac80e9a062f71d25778/image.png)

## Entities

#### `attendance_categories`

* Contains the names for the attendance_categories set in the administration panel and displayed when a new procol create session is started.

#### `legals`

* Contains the content for the `Impressum` and `Datenschutz` page.

#### `logo`

* Contains the header logo stored as a base64-decoded image stored as a bytestring.

#### `mail_dispatch_settings`

* Indicates whether emails should be sent or not.

#### `mail_receiver`

* Contains all email adresses, that should receive an email, if a new procol is created.

#### `mail_templates`

* Contains the template for email subject and body.

#### `protocol_attendances`

* Contains the names of all attendees for each protocol.
* There is no relation to the `attendance_categories` on purpose. Otherwise a check needs to be implemented to disable the deleting of categories, if they were used in a protocol. This would result in many unusable table entries.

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