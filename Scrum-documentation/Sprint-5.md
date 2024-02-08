# **<span dir="">Sprint 5:</span> 19. Dec 2023 - 16. Jan 2024**

## **<span dir="">Introduction:</span>**

<span dir="">The last big feature that is missing is a role system for the users so that not everybody is allowed to write new protocols and make changes to the admin panel.</span>

<span dir="">Another big feature that we want to implement in this sprint is the protocol session, that enables users to easily join the attendance list of a protocol while the protocol is written</span>

<span dir="">Despite these main features of the sprint, there are also some legal necessities missing like the Impressum & Datenschutz and also a reference to old protocols</span>

## **<span dir="">Sprint planning:</span>**

**<span dir="">User Stories planned:</span>**

* [<span dir="">all protocols as json download</span>](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-233/all-protocols-in-json-download)
* [<span dir="">send emails when protocol is created</span>](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-234/send-emails-when-protocol-is-created)
* [<span dir="">impressum & datenschutz</span>](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-235/impressum-datenschutz)
* [<span dir="">protocol creation session</span>](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-229/protocol-creation-session)
* [<span dir="">user roles</span>](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-230/user-roles)
* [<span dir="">migration of old protocols</span>](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-231/migration-of-old-protocols)

The resulting sum of user story points in this sprint is: **36**

## **<span dir="">Standups:</span>**

[**<span dir="">user roles</span>**](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-230/user-roles)

* <span dir="">added user roles in the backend. There are only two roles: Admin & Recorder.</span>
  * Therefore the roles are booleans inside the user object. 
  * If there would be more roles, they should be displayed differently, because it would get messy. But since we only have 2 roles, the display as boolean is presentably.
* <span dir="">extended middleware to take into account whether the user is an Admin or a Recorder</span>
* <span dir="">added GET /users?pageSize={size}&page={page}&id={id} - to search for users</span>
* <span dir="">added DEL/GET /users/{userId}role/{roleId}/ - for updating the user roles</span>
* <span dir="">the first user to login is admin by default</span>
* <span dir="">extended the user object in the frontend to take the roles into account</span>
* <span dir="">display only valid urls in header for the corresponding roles</span>
* <span dir="">because there was no mockup for the roles admin section we had to create one first</span>
  * <span dir="">we reuse the same StringList components for managing the roles</span>

[**<span dir="">impressum & datenschutz</span>**](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-235/impressum-datenschutz)

* <span dir="">added GET&PUT /legals - which returns the plain markdown of the legals</span>
* <span dir="">simply display the legal with the react-markdown</span>
* added section to edit the leagals in the admin panel
  * we were able to reuse the markdown editor for this part and the implementation was straight forward

[**<span dir="">all protocols as json download</span>**](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-233/all-protocols-in-json-download)

* <span dir="">created GET /protocols/export - returns all the protocols that are in the database</span>
* <span dir="">added simple download button to the other section of the admin panel, that downloads all the protocols as a json</span>

[**<span dir="">protocol creation session</span>**](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-229/protocol-creation-session)

* <span dir="">we save whether or not a session is running in the database by simply saving 1 for yes and 0 for no in a table</span>
* <span dir="">added GET /session that returns whether or not a session is running</span>
* <span dir="">added DEL /session to stop a session from running</span>
* <span dir="">added POST /session to start a session</span>
* <span dir="">added GET /session/attendees to get the attendees for the session</span>
* <span dir="">added POST /session/attendees to add new names to the attendees</span>
* <span dir="">the session closes once the protocol gets completed automatically</span>
* <span dir="">the previous state management for the app was not responsive</span>
  * <span dir="">we decided to use an established library </span>[<span dir="">zustand</span>](https://github.com/pmndrs/zustand)<span dir=""> to create a global store</span>
* <span dir="">the attendance list fetches every second the attendees for the current session and adds them to the pending list</span>
  * <span dir="">we keep a list on the client which attendees we already remove & added to the attendants list, to not add them again</span>
  * <span dir="">we had some state issues on the client side, which were resolved by using setInterval and using useRef instead of useState</span>

[**<span dir="">send emails when protocol is created</span>**](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-234/send-emails-when-protocol-is-created)

* <span dir="">after some research we ended up using </span>[<span dir="">nodemailer</span>](https://github.com/nodemailer/nodemailer)<span dir=""> for sending the mails, because its well known and established. We had no issues at all integrating nodemailer</span>
* <span dir="">as soon as a new protocol is created the email gets send out to all the mail receiver</span>
* <span dir="">add GET/PUT mails/templates to set the the mail template</span>
* <span dir="">add GET/PUT mails/dispatch to set whether or not the mails should be sent</span>
* <span dir="">add GET/PUT mails/receiver to set the the mail receivers</span>
* <span dir="">We use </span>[<span dir="">Handlebars</span>](https://github.com/handlebars-lang/handlebars.js/)<span dir=""> for filling the variables in the mail templates with actual content. Variables can be used by writing {{ variable }}</span>
* <span dir="">Because the Mail templates are valid HTML we ended up searching for a HTML editor in the frontend for editing the templates</span>
  * <span dir="">We found a react wrapper for </span>[<span dir="">Codemirror</span>](https://uiwjs.github.io/react-codemirror/)<span dir="">, which is a well established code editor that is modular, easy to use, lightweight and supports all of our needs</span>

[**migration of old protocols**](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-231/migration-of-old-protocols)

* added link to old protocol side in the footer

## **<span dir="">Sprint Review:</span>**

[Demo commit](https://git.thm.de/jayt30/proto-gen/-/commit/9cf53137f876cf1b2fd7fb461cdca74c0b2ab77f "Merge branch 'feature/local-ldap-server' into 'dev'")

* there is now an entire Email section in the admin panel
  * the user is able to set the header of the email
  * add/remove new Email receiver
  * there is a full on working HTML Editor to edit the Email template
    * it fully supports variables and is correctly sent to the email receiver list
  * the user can disable the Email dispatch with one click
* There is a RichText Editor for both impressum & datenschutz to set the content of the impressum
  * everything is correctly displayed
* When a new protocol is created a new session also starts
  * users are able to enter a session via the link displayed in the header
    * already logged in users do not have to enter their name
  * newly entered users are added to the attendance list automatically
    * users can't join twice
  * the pilos room is displayed in the header when a session is running
  * the session closes automatically upon leaving or finishing the protocol
* there is now a roles section in the header
  * the admin is able to manage roles of different users
  * it was mentioned that the UX can be improved by a lot
    * Suggested was a search bar and a more convenient design
* the json download button is missing an authentication header, this is probably due to some changes that happened during merging
* there is now a link displayed in the footer of the page linking to the old protocols

## **<span dir="">Metrics:</span>**

* [**Burndown**](https://youtrack.mni.thm.de/agiles/122-269/current?chart)
* [**Tickets**](https://youtrack.mni.thm.de/reports/issuesPerAssignee/193-43?line=user)
* [**Time**](https://youtrack.mni.thm.de/reports/time/136-196?line=user)

## **<span dir="">Risks and Issues:</span>**

Every feature should be tested post Sprint finish again, to test whether or not anything broke during the merge of newly developed features. Even if these features are minimal, with an automated test for the Protocol Download Button we would't have faced this issue.