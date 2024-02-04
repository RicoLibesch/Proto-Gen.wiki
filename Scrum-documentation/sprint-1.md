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
