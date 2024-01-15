[[_TOC_]]

# Sprint 1: 24 Oct - 7. Nov 2023

## **<span dir="">Introduction:</span>**

<span dir="">We are at the start of the project, but we already laid out our tech-stack and created mockups for the app. Therefore we don’t need to do a lot of research and can fairly quickly start working on the implementation.</span>

<span dir="">Our goal for the sprint is a rough MVP for the protocol generator. The user should be able to write protocols & view them and see them on the landing page.</span>

## **<span dir="">Sprint Planning:</span>** 

**<span dir="">User stories planned:</span>** 

* [<span dir="">As a user i want to read an existing protocol because i want to be up to date</span>](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-54/As-a-user-i-want-to-read-an-existing-protocol-because-i-want-to-be-up-to-date)
* [<span dir="">dev setup</span>](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-76/dev-setup)
* [<span dir="">As a user I want to see all protocols on the landing page to be able to read protocols for older meetings </span>](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-82/As-a-user-I-want-to-see-all-protocols-on-the-landing-page-to-be-able-to-read-protocols-for-older-meetings)
* [<span dir="">As a Protocoller I want to create new protocols to write down the events during the meeting</span>](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-91/As-a-Protocoller-I-want-to-create-new-protocols-to-write-down-the-events-during-the-meeting)
* [<span dir="">Correspondence on the subject of LDAP/CAS and legal aspects of protocol processing</span>](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-113/Correspondence-on-the-subject-of-LDAP-CAS-and-legal-aspects-of-protocol-processing)
* <span dir="">The resulting sum of story points in this sprint was: **35**</span>

<span dir="">The user stories represent a very minimalistic MVP of our project. We do need to research LDAP/CAS, because we are unsure about our legal position regarding user authentication.</span>

## **<span dir="">Stand ups:</span>**

[**<span dir="">As a Recorder I want to create new protocols to write down the events during the meeting</span>**](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-91/As-a-Protocoller-I-want-to-create-new-protocols-to-write-down-the-events-during-the-meeting)

* <span dir="">One of the main features of the Website was going to be a convenient Rich Text Editor, upon research for a suitable editor some issues were found:</span>
  * <span dir="">Some editors had issues with the restricted CSS access of NextJs</span>
  * <span dir="">Many React editors were outdated.</span>
* <span dir="">After a while a suitable editor was found</span> **<span dir="">https://uiwjs.github.io/react-md-editor/</span>**
  * <span dir="">The main issue was loading the editor dynamically, thankfully this library supports NextJS natively and we were able to use it</span>

[**<span dir="">As a user i want to read an existing protocol because i want to be up to date</span>**](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-54/As-a-user-i-want-to-read-an-existing-protocol-because-i-want-to-be-up-to-date)

* <span dir="">The main challenge was to display the protocols content as rendered markdown. We settled on an established library called </span>[<span dir="">react-markdown</span>](https://github.com/remarkjs/react-markdown)<span dir=""> which allows us to render a string containing markdown. </span>
* <span dir="">The dynamic routing was natively supported by Nexts Router</span>
* <span dir="">Error handling was implemented by using the Nexts \_error.tsx page, which allows us to display generic error messages if a specific URL is not valid.</span>

[**<span dir="">Correspondence on the subject of LDAP/CAS and legal aspects of protocol processing</span>**](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-113/Correspondence-on-the-subject-of-LDAP-CAS-and-legal-aspects-of-protocol-processing)

* <span dir="">we are waiting for an answer on that part</span>

[**<span dir="">dev setup</span>**](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-76/dev-setup)

* <span dir="">One key component, to keep the app portable, was to containerize it via Docker. Unfortunately a lot of problems started to pop up once we tried containerizing Strapi and our missing knowledge regarding Strapi did not help with the situation. A lot of concerns and uncertainties regarding the later LDAP integration started to boil up, because there was no predefined authentication via LDAP. At some point Jonas & Aziz suggested they did not want to continue working with Strapi and instead would prefer a simple express backend, this was approved with the rest of the team. The major deciding points were, that they did not have enough experience to reliably containerize Strapi and that they already were quite a big leap behind the frontend development. Another big reason was to split the Frontend and Backend up, instead of using NextJs as the Backend. This way both parts would work independently and could also be replaced that way.</span>

<span dir="">A lot of time was spent getting used to Docker and doing research regarding Docker & Express, once it was obvious that we would not continue using Strapi</span>

<span dir="">Because the backend did not keep up with the frontend development we had issues implementing all the logic regarding endpoints</span>

* <span dir="">our solution for the time begin was a simulated backend response by serving a local json file from the frontend server</span>
* <span dir="">that way we are able to implement the entire fetch logic in the frontend and would just need to change the URLs once the backend implemented the endpoints</span>

## **<span dir="">Sprint Review:</span>**

[<span dir="">Demo commit</span>](https://git.thm.de/jayt30/proto-gen/-/commit/fc6bd44e64950eda1e3e8e68304dc5a2c0a3452c "fix: markdown padding top")

* <span dir="">The protocols are visible on the landing page</span>
  * <span dir="">the grid layout is responsive</span>
  * <span dir="">the list is sorted by date</span>
  * <span dir="">but the list is fetched from a local file</span>
* <span dir="">It is possible to view a individual protocol by clicking on it on the landing page</span>
  * <span dir="">if the protocol does not exists an error message is displayed</span>
  * <span dir="">all relevant information is displayed</span>
  * <span dir="">but the protocol is fetch from a local file</span>
* <span dir="">There is a header with all the links</span>
  * <span dir="">you can press on each link</span>
* <span dir="">protocol creation is semi possible</span>
  * <span dir="">user is able to write the protocol</span>
  * <span dir="">user can select the type of protocol</span>
  * <span dir="">but he is not able to actually create the protocol</span>
* <span dir="">there has not been an update about the legal information, we are waiting on a response</span>

## **<span dir="">Metrics:</span>** 

* [**Burndownchart**](https://youtrack.mni.thm.de/agiles/122-269/123-699?chart)
* [**Tickets**](https://youtrack.mni.thm.de/reports/issuesPerAssignee/193-39?line=user)
* [**Time**](https://youtrack.mni.thm.de/reports/time/136-192?line=user)

## **<span dir="">Issues and Risks:</span>**

<span dir="">The main issue that came up this sprint was an underestimation regarding the time to get familiar with Strapi. This caused a chain reaction in the entire development process, which resulted in not only in-complete frontend features, but also a non existing backend.</span>

<span dir="">The main takeaway is that we should definitely put more research into the technology before we actually plan on using it. Because of our split research at the beginning of **Sprint-0**, we ended up with NextJS as the Frontend without using its powerful Backend features and instead settled on a conventional Express Backend, because we did not have enough time to also get familiar with the NextJSs Backend capabilities and instead had to rely on already familiar technologies.</span>

# **<span dir="">Sprint 2: 7. Nov - 21. Nov 23</span>**

## **<span dir="">Introduction:</span>** 

Due to <span dir="">our more than terrific start of the project, we were unable to fully finish a single user story. The main goal of this sprint is, to finish the previous user stories, which are mostly done frontend wise, but are not started at all backend wise. So that by the end of the sprint, we have a working backend and frontend, that are actually communicating with each other.</span>

<span dir="">Because we are mostly done with the frontend implementation of the previous user stories, we also plan on more frontend heavy features, like the attendance list and mobile support</span>

## **<span dir="">Sprint planning:</span>**

**<span dir="">User stories planned:</span>**

* [<span dir="">As a user i want to read an existing protocol because i want to be up to date</span>](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-54/As-a-user-i-want-to-read-an-existing-protocol-because-i-want-to-be-up-to-date)
* [<span dir="">dev setup</span>](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-76/dev-setup)
* [<span dir="">As a user I want to see all protocols on the landing page to be able to read protocols for older meetings </span>](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-82/As-a-user-I-want-to-see-all-protocols-on-the-landing-page-to-be-able-to-read-protocols-for-older-meetings)
* [<span dir="">As a Protocoller I want to create new protocols to write down the events during the meeting</span>](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-91/As-a-Protocoller-I-want-to-create-new-protocols-to-write-down-the-events-during-the-meeting)
* [<span dir="">Correspondence on the subject of LDAP/CAS and legal aspects of protocol processing</span>](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-113/Correspondence-on-the-subject-of-LDAP-CAS-and-legal-aspects-of-protocol-processing)
* [<span dir="">A user is able to switch between next and previous protocol</span>](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-56/A-user-is-able-to-switch-between-next-and-previous-protocol)
* [<span dir="">As a user I want to add new attendance to the protocol i am writing</span>](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-123/As-a-user-I-want-to-add-new-attendance-to-the-protocol-i-am-writing)
* [<span dir="">As a user, I also want to use all functions via mobile devices.</span>](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-137/As-a-user-I-also-want-to-use-all-functions-via-mobile-devices.)

<span dir="">The resulting sum of story points in this sprint is: **64**</span>

* <span dir="">This is obviously way beyond our velocity of the previous sprint, but because a majority of those stories are mostly done, the actual sum is more like: **approx. 30-35**</span>

<span dir="">These user stories represent a MVP for our project. Main goal of this sprint is to create a functional backend, connect the previous written frontend code with the backend and implement missing MVP features like the attendance list.</span>

## **<span dir="">Stand ups:</span>**

[**<span dir="">As a user, I also want to use all functions via mobile devices.</span>**](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-137/As-a-user-I-also-want-to-use-all-functions-via-mobile-devices.)

* <span dir="">Most components on the website are easy to make responsive, by simply changing the order they are displayed in or their size. This was used to make all of the website's components responsive on mobile.</span>
  * <span dir="">tailwinds powerful selectos made it easy to adjust for display changes</span>
  * <span dir="">using flex boxes also made it easy to adjust to display sizes</span>
* <span dir="">An issue we encountered was the header, usually the header of a website completely changes its appearance on a mobile view</span>
  * <span dir="">because we are using \_document.tsx from Next, to always display the header on a page we were quiet limited on the responsiveness</span>
  * <span dir="">The issue was, that the \_document.tsx always gets rendered from the server and not form the client and we were not able to listen to client sided display changes that way</span>
    * <span dir="">we were not able to resolve this issue in this sprint</span>

[**<span dir="">As a user I want to add new attendance to the protocol i am writing</span>**](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-123/As-a-user-I-want-to-add-new-attendance-to-the-protocol-i-am-writing)

* <span dir="">The attendance list of the protocol was implemented in its own component</span>
* <span dir="">by utilizing reacts powerful state management it was fairly straightforward to implement the drag & drop functionality </span>
* <span dir="">in the component is an interface defined representing an attendance list, which simply maps a category to a string\[\] of names</span>
* <span dir="">the component displays the given attendance prop and reports changes to it via the update callback</span>
* <span dir="">this way logic of the list is completely hidden from the components usage and can be easily reused or extended in the future</span>

[**<span dir="">A user is able to switch between next and previous protocol</span>**](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-56/A-user-is-able-to-switch-between-next-and-previous-protocol)

* <span dir="">We need to know, whether or not a next/previous protocol exists:</span>
  * <span dir="">upon entering the side we fetch the protocols previous id and the protocols next id</span>
  * <span dir="">if the backend response to that request is valid, we know the previous/next button can be pressed</span>

[**<span dir="">dev setup</span>**](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-76/dev-setup)

* <span dir="">First the NodeJs/Express project had to be initialized and getting it to work in a Docker container</span>
* <span dir="">Next the Postgres database was set up in its own container</span>
* <span dir="">Adjust Swagger API Documentation to match express backend instead of strapi</span>
* <span dir="">Because we did not have a server from the THM yet, we decided to rent a simple server by ourselves in order to test the CI/CD</span>
  * <span dir="">We had quite some issues regarding dind (Docker in Docker)</span>
  * <span dir="">DinD had privilege issues which we were not able to resolve, instead we solved this by moving to a docker executor for the pipeline</span>
* doing research about testing api endpoints: ended up using jest
* adding test stage to the pipeline
  * had issues with keeping up with the rest of the development, because a lot of time was spent getting used with jest

[**<span dir="">As a user i want to read an existing protocol because i want to be up to date</span>**](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-54/As-a-user-i-want-to-read-an-existing-protocol-because-i-want-to-be-up-to-date)

* <span dir="">Created GET /protocols/{id} endpoint, which returns the protocol with the corresponding id.</span>
* <span dir="">Consume the API endpoint to retrieve protocol information from a database.</span>
* <span dir="">Add Security protection against Cross-Site Scripting (XSS) in the Markdown editor. </span>[<span dir="">react-markdown</span>](https://github.com/remarkjs/react-markdown)<span dir=""> provides a function for that purpose.</span>

[**<span dir="">As a user I want to see all protocols on the landing page to be able to read protocols for older meetings</span>**](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-82/As-a-user-I-want-to-see-all-protocols-on-the-landing-page-to-be-able-to-read-protocols-for-older-meetings)

* <span dir="">Created GET /protocols endpoint, which returns all available protocols</span>

[**<span dir="">As a Protocoller I want to create new protocols to write down the events during the meeting</span>**](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-91/As-a-Protocoller-I-want-to-create-new-protocols-to-write-down-the-events-during-the-meeting)

* <span dir="">Created POST /protocols endpoint, to create a new protocol. The protocol is tested for its completeness and only added to the database if all fields are valid.</span>

## **<span dir="">Sprint review:</span>**

[<span dir="">Demo commit</span>](https://git.thm.de/jayt30/proto-gen/-/tree/5920ecccac7db4aa3fb1d5840f0f7c982a6e3829)

* <span dir="">The backend and the frontend are actually connected</span>
  * <span dir="">all of the previously simulated response are now replaced with the actual backend responses</span>
* <span dir="">The user is able to see all protocols on the landing page, read an existing protocol and create a new protocol.</span>
  * <span dir="">It is possible to add new attendees to the attendance list of the protocol</span>
* <span dir="">When reading a protocol, the user is able to click to the next/previous protocol</span>
  * <span dir="">the buttons get disabled once there is no next/previous protocol</span>
* <span dir="">It is possible to start the entire backend via a simple docker compose</span>
* <span dir="">the CI/CD pipeline does run but not for the correct/dev branch yet</span>
  * <span dir="">all of the implemented backend tests are running</span>, but only in an older branch than dev
* <span dir="">the website is fully functional on mobile devices</span>
  * <span dir="">except its header, which works, but does not change its format correctly to mobile</span>
  * <span dir="">this is not a problem right now, but in the future, when we display more than just one link in the header, this will become an issue</span>

## **<span dir="">Metrics:</span>** 

* [**Burndownchart**](https://youtrack.mni.thm.de/agiles/122-269/123-750?chart)
* [**Tickets**](https://youtrack.mni.thm.de/reports/issuesPerAssignee/193-40?line=user)
* [**Time**](https://youtrack.mni.thm.de/reports/time/136-193?line=user)

## **<span dir="">Issues and Risks:</span>**

<span dir="">One big issue we had was regarding the CI/CD. Our Server that runs the Gitlab Runner is not powerful at all and takes ages to run the pipeline. Because we are going to use the THM LDAP in the future, it is necessary for us to move on from that Server, because that server is not in the THM network.</span>

# **<span dir="">Sprint 3: 21. Nov - 05. Dec 2023</span>**

## **<span dir="">Introduction:</span>**

<span dir="">We finished our MVP goals with the previous sprint, now we want to focus on feature extensions compared to the current protocol generator. One requested Feature is the download function for a specific protocol. Another one, in preparation for the User system, is an administrator panel, that allows the admins of the page to make changes, like adjusting the logo or setting the protocol templates etc. The admin panel is going to be our main focus of this sprint, as this feature is going to play a central role in the future of the app.</span>

## **<span dir="">Sprint planning:</span>**

**<span dir="">User Stories planned:</span>**

* [<span dir="">as a user i want to see the attendance list on the protocol view</span>](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-171/as-a-user-i-want-to-see-the-attendance-list-on-the-protocol-view)
* [<span dir="">As a user, I also want to use all functions via mobile devices.</span>](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-137/As-a-user-I-also-want-to-use-all-functions-via-mobile-devices.)
* [<span dir="">As an administrator, I would like to be able to make changes to the website via the administration panel.</span>](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-148/As-an-administrator-I-would-like-to-be-able-to-make-changes-to-the-website-via-the-administration-panel.)
* [<span dir="">dev setup</span>](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-76/dev-setup)
* [<span dir="">As a user, I want to download the protocol as a pdf on the protocol view page.</span>](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-124/As-a-user-I-want-to-download-the-protocol-as-a-pdf-on-the-protocol-view-page.)
* [<span dir="">As a user i want to see important links & information at the bottom of all pages</span>](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-163/As-a-user-i-want-to-see-important-links-information-at-the-bottom-of-all-pages)

<span dir="">The resulting sum of story points in this sprint is: **50**</span>

* <span dir="">The dev setup & see all functions via mobile devices stories are almost finished, therefore the actual story points are more like: **approx. 30-35**</span>

## **<span dir="">Stand ups:</span>**

[**<span dir="">as a user i want to see the attendance list on the protocol view</span>**](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-171/as-a-user-i-want-to-see-the-attendance-list-on-the-protocol-view)

* <span dir="">Because we implemented the previous attendance list for the protocol creation in a modular way, we can reuse the same component for the protocol view and simply pass a prop that disallows editing.</span>

[**<span dir="">As a user, I also want to use all functions via mobile devices.</span>**](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-137/As-a-user-I-also-want-to-use-all-functions-via-mobile-devices.)

* <span dir="">The only remaining issue of this story was the mobile header. After some research we found out that we can make use of a Layout instead of relying on the \_document.tsx from NextJs. That way our Layout can be rendered on the client side and that fixes all of our previous issues.</span>

[**<span dir="">As an administrator, I would like to be able to make changes to the website via the administration panel.</span>**](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-148/As-an-administrator-I-would-like-to-be-able-to-make-changes-to-the-website-via-the-administration-panel.)

* <span dir="">First we had to create a mockup modeling the admin panel: </span><span dir="">https://www.figma.com/file/zCxitHtih3UZlTOdUaFHpP/AdminPanel?type=design&mode=design&t=Pt8wdt8BLlS0gGt0-0</span>
* <span dir="">Each section of the admin panel is on its own page, making it easy to extend & maintain</span>
* <span dir="">Most of the admin panels components represent some kind of list</span>
  * <span dir="">therefore we decided to create a modular component that is able of handling all of the different use cases in the admin panel</span>
  * <span dir="">There is now one StringList.tsx component, that allows the user to display a list of strings, create new ones, and move them via. drag and drop.</span>
* <span dir="">We had some troubles deciding on how to store the logo in the database, we ended up storing a base64 representation of the image</span>
  * <span dir="">which resulted in some problems, because the images are usually pretty big (compared to JSON objects) we had to adjust the request body size in the backend and transform the data first into bytes, before storing them in the database as they are too big for VARCHARS</span>
* <span dir="">Because we had to order the attendance list categories, we decided to give each category a oder-value that represents their order</span>
  * <span dir="">Now that the attendance categories are modular we had to adjust the database schema to make sure, that we do not delete previously used categories in older protocols</span>

[**dev setup**](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-76/dev-setup)

* extended pipeline to push the build stage to the registry
  * had major issues build docker image inside another docker container - performance was horrible
  * was not able to resolve the issue yet
* finished writing tests for the previous endpoints
* Mert had quite some issues writing tests for the admin panel while the admin panel was still in development
  * he did not manage to fully test the new admin panel endpoints by the end of the sprint
* another issues that started to pop up was very low code coverage
  * after some investigation, Mert discovered that he had to split up the controller & service test mocking in order to actually gain good code coverage
  * a lot of time was spent to re-write previous tests

[**<span dir="">As a user, I want to download the protocol as a pdf on the protocol view page.</span>**](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-124/As-a-user-I-want-to-download-the-protocol-as-a-pdf-on-the-protocol-view-page.)

* <span dir="">We decided to render the protocols content on the client side to keep things more simple</span>
  * Many different libraries were tested, we ended up using [jsPDF](https://github.com/parallax/jsPDF)<span dir=""> to render html content into a PDF. We simple had to pass the element that we wanted to be rendered to jsPDF, and jsPDF did take care from that point on </span>
* <span dir="">There were some issues with rendering in the PDF:</span>
  * <span dir="">Empty pages were added </span>
  * <span dir="">content was cut off</span>
  * <span dir="">variations in rendering across different browsers.</span>

[**<span dir="">As a user i want to see important links & information at the bottom of all pages</span>**](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-163/As-a-user-i-want-to-see-important-links-information-at-the-bottom-of-all-pages)

* <span dir="">Mockups were already made for the footer</span>
* <span dir="">the main feature of the footer was going to be the dynamic social links that can be set from the admin panel</span>
  * <span dir="">we ended up with a fixed amount of socials that can be displayed and simple mapped their name to a logo</span>
  * <span dir="">we fetch the socials from the backend and only display the ones where an url has been set</span>
* <span dir="">We can easily display the footer on all pages, by including the footer in the Layout component</span>

## **<span dir="">Sprint review:</span>**

[<span dir="">Demo commit</span>](https://git.thm.de/jayt30/proto-gen/-/tree/0fdb593bf6cfe99f962790d18e4190910cff9e0e)<span dir="">:</span>

* <span dir="">there is an admin panel displayed in the header</span>
  * <span dir="">you can click on the admin panel and get forwarded to the admin panel</span>
  * <span dir="">the user can upload a custom logo (only PNGs)</span>
  * <span dir="">the user can select protocol templates, create new ones and edit the existing ones</span>
  * <span dir="">the user can add emails to the email receiver list</span>
    * <span dir="">and delete existing ones</span>
  * <span dir="">the user can customize their socials and set their url</span>
  * <span dir="">the user is able to add, remove & move attendance categories</span>
* <span dir="">the footer is display on all pages of the website</span>
  * <span dir="">the footer fetches the correct socials from the backend</span>
  * <span dir="">the footer only displays set socials</span>
* <span dir="">there is a download button displayed on the protocol view page</span>
  * <span dir="">the user is able to download the protocol as a PDF upon clicking on the button</span>
* <span dir="">the attendance list is correctly displayed on the protocol view</span>
  * <span dir="">the user is not able to make changes to the attendance list</span>
* <span dir="">the header adjusts to mobile devices</span>

## **<span dir="">Metrics:</span>**

* [**Burndownchart**](https://youtrack.mni.thm.de/agiles/122-269/123-761?chart)
* [**Tickets**](https://youtrack.mni.thm.de/reports/issuesPerAssignee/193-41?line=user)
* [**Time**](https://youtrack.mni.thm.de/reports/time/136-194?line=user)

## **<span dir="">Risks and Issues:</span>**

Main issue in this sprint was testing the entire app, it became quite obvious that the test were always going to be delayed if not the same persons writing the feature also writes the tests. Because we still have not received the THM server and our next sprint is going to be the LDAP authentication

# **<span dir="">Sprint 4: 05. Dec - 19. Dec 2023</span>**

## **<span dir="">Introduction:</span>**

<span dir="">We laid out the base for a user system in the previous sprint and we can now work on actual user authentication and the LDAP integration. Because we added so many new important endpoints in the previous sprint, it is really important that we correctly test the backend for its functionality. The main features in this sprint are therefore going to be testing and user authentication.</span>

## **<span dir="">Sprint planning:</span>**

**<span dir="">User Stories planned:</span>**

* [<span dir="">as a user i want to see whether or not im logged in</span>](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-200/as-a-user-i-want-to-see-whether-or-not-im-logged-in)
* [<span dir="">as a user i want to switch to differnet pages of the protocol list</span>](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-170/as-a-user-i-want-to-switch-to-differnet-pages-of-the-protocol-list)
* [<span dir="">As an administrator, I would like to be able to make changes to the website via the administration panel.</span>](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-148/As-an-administrator-I-would-like-to-be-able-to-make-changes-to-the-website-via-the-administration-panel.)
* [<span dir="">As a user, I want to be able to download a PDF that includes an attendance list alongside the content.</span>](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-201/As-a-user-I-want-to-be-able-to-download-a-PDF-that-includes-an-attendance-list-alongside-the-content.)
* [<span dir="">as a user i want to be able to log into my account</span>](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-198/as-a-user-i-want-to-be-able-to-log-into-my-account)
* [<span dir="">dev setup</span>](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-206/dev-setup)

<span dir="">The resulting sum of story points in this sprint is: **54**</span>

* <span dir="">We include the admin panel user story, because we did not finish the backend tests for the admin panel in the previous sprint, but because the frontend & backend functionalities are already implemented it is almost finished. The actual story points are more like: **approx. 35**</span>

## **<span dir="">Stand ups:</span>**

[**<span dir="">As an administrator, I would like to be able to make changes to the website via the administration panel.</span>**](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-148/As-an-administrator-I-would-like-to-be-able-to-make-changes-to-the-website-via-the-administration-panel.)

* <span dir="">testing endpoints for the Admin Panel **Finished** (took a lot of time to rewrite the tests)</span>

[**<span dir="">as a user i want to see whether or not im logged in</span>**](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-200/as-a-user-i-want-to-see-whether-or-not-im-logged-in)

* <span dir="">we just had to check if there is an authentication token present in the local storage, if so we are logged in, if not we aren't</span>
* <span dir="">we display the first 2 letters of the username in the profile if we are logged in</span>
* <span dir="">because we do not get any information about the user itself, only the auth token, we have to save the username/kennung in the local storage</span>
  * <span dir="">this is not optimal at all and we definitely need to change that in the future</span>

[**as a user i want to switch to different pages of the protocol list**](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-170/as-a-user-i-want-to-switch-to-differnet-pages-of-the-protocol-list)

* <span dir="">adjusted GET /protocols to accept parameters pageSize & page</span>
* <span dir="">displayed the protocol container in a fixed grid</span>
* <span dir="">save the current page of the app as an url query</span>
* <span dir="">some issues regarding the NextJS router started to show up</span>
  * <span dir="">sometimes the displayed protocols did not match the page we were on</span>
  * <span dir="">after some intense debugging we found out that the query parameter from the router are undefined until the router gets ready and we had to wait until the router is ready in the useEffect hook</span>

[**<span dir="">As a user, I want to be able to download a PDF that includes an attendance list alongside the content.</span>**](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-201/As-a-user-I-want-to-be-able-to-download-a-PDF-that-includes-an-attendance-list-alongside-the-content.)

* <span dir="">we had some major compatibility issues with jsPDF, because the attendance list is a pretty heavily styled component and jsPDF had issues rendering it correctly</span>
* <span dir="">After a lot of trial and error we decided not to render the attendance list component in the PDF and instead render the attendance list as a simple text list.</span>
* <span dir="">Thankfully jsPDF natively supports rendering text and we had no further issues</span>

[**<span dir="">as a user i want to be able to log into my account</span>**](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-198/as-a-user-i-want-to-be-able-to-log-into-my-account)

* <span dir="">did some research on user authentication in general</span>
  * <span dir="">settled on JWT as it is pretty basic</span>
* <span dir="">integrating the previous WIP LDAP Script into the backend</span>
  * <span dir="">some development issues regarding the VPN as we have to be in the THM network for testing the LDAP authentication and WSL was not able to resolve to the local Docker container when using a VPN. </span>
  * <span dir="">This issues was solved by using Docker Desktop for Windows</span>
* <span dir="">User authentication -> user receives a JWT token</span>
* <span dir="">User only gets stored in the database upon login</span>
* <span dir="">implemented authentication middleware for restricted endpoints</span>
* <span dir="">the login page was a simple form with 2 input fields and a submit button</span>
  * <span dir="">upon login we store the Auth token in the local storage and use it</span>

[**<span dir="">dev setup</span>**](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-206/dev-setup)

* <span dir="">Searched for a library/framework that is able to run in a shell for testing the frontend in the Pipeline</span>
* <span dir="">Researched and chose Cypress and started looking things up and writing some dummy tests </span>
* because we had so many issues with DinD we switch to kaniko (from Google), because it is optimized for building docker images inside containers
  * this fully resolved our performance issues
* extended the pipeline with a deploy stage
  * we created a pair of ssh-keys
  * public key got pushed to the deployment server
  * private key is stored in the gitlab variables
  * in the pipeline an alpine image is deployed and receives the private key
  * which then fetches the repo and executes the build steps
* Mert spent most of his time rewriting the old tests and finish testing the admin panel endpoints

<span dir="">We had quite some time management issues, because this sprint heavily relied on a server that is hosted inside the THM network and only we received that a couple of days before the end of the sprint. We were only able to test the app vertically at the same day as the end of the sprint.</span>

## **<span dir="">Sprint review:</span>**

[<span dir="">Demo commit</span>](https://git.thm.de/jayt30/proto-gen/-/tree/323819508a4cd777bbe973c187eb07b8371697ee)<span dir="">:</span>

* <span dir="">the user does not see the admin panel if he is not logged in</span>
* <span dir="">the user can not make any changes to the admin panel nor create a new protocol</span>
* <span dir="">the user is able to log into the app with his LDAP credentials</span>
  * <span dir="">the login is persistent and the user stays logged in even after refreshing the website</span>
* <span dir="">when the user is logged in he can use all the app functions</span>
* <span dir="">the backend is tested now fully tested with an acceptable code coverage</span>
* <span dir="">the user is able able to switch to different pages on the homepage</span>
* <span dir="">the PDF of the protocol now contains a dedicated site for the attendance list</span>

## **<span dir="">Metrics:</span>**

* [**Burndown**](https://youtrack.mni.thm.de/agiles/122-269/123-776?chart)
* [**Tickets**](https://youtrack.mni.thm.de/reports/issuesPerAssignee/193-42?line=user)
* [**Time**](https://youtrack.mni.thm.de/reports/time/136-195?line=user)

## **<span dir="">Risks and Issues:</span>**

Main issue in this sprint was the delayed arrival of our THM server, which resulted in many a more difficult development process, because we were not able to use the deployed backend in the frontend and instead had to rely on mocking the authentication for almost the entire development process.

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

## **<span dir="">Metrics:</span>**

* [**Burndown**](https://youtrack.mni.thm.de/agiles/122-269/current?chart)
* [**Tickets**](https://youtrack.mni.thm.de/reports/issuesPerAssignee/193-43?line=user)
* [**Time**](https://youtrack.mni.thm.de/reports/time/136-196?line=user)

## **<span dir="">Risks and Issues:</span>**