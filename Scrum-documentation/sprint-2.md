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
