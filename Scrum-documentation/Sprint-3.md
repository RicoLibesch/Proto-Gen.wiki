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
  * <span dir="">Now that the attendance categories are modular we had to adjust the database schema to make sure, that we do not delete previously used categories in older protocols</span>.
    * Therefore the categories inside a protocol get stored as strings, instead of a reference to a protocol_type id.
* Since the email receiver are just email adresses without further information or attributes, we only implemented a GET endpoint, to receive all mail receiver and a PUT endpoint to update the entire list.
  * Normally there are just two to five email receiver, so there won't be too much overhead of updating the whole list and it enables a nicer workflow for the Administrator who is updating the receiver list.
  * In the backend, there are several checks including a check for valid mail adresses.
  * Furthermore we start a transaction before updating the receiver list in the database.
    * the current list gets deleted and the new mail adresses get inserted afterwards.
    * If an error occurs while inserting, the whole transaction is rolled back. Because of this we don't need to store the old receiver list in case an error occurs while updating the receivers. 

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