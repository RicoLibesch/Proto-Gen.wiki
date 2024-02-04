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
