## **Introduction:**

This sprint is meant as a preparation for the upcoming actual sprints. The goal of this sprint is to prepare artifacts and do initial research for the project. Main artifacts that we want is, a Mindmap containing a rough estimate of or project features. A layout of User stories that we are going to implement, basic moodboard & mockups for the page and a first database design.

## **Sprint panning:**

**User stories planned:**

* [create user stories ](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-2/create-user-stories)
* [create Mockups ](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-3/create-Mockups)
* [create a Domain model ](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-4/create-a-Domain-model)
* [creating personas ](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-5/creating-personas)
* [create a moodboard ](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-6/create-a-moodboard)
* [create a Mindmap](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-7/create-a-Mindmap)
* [evaluation of techstack](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-9/evaluation-of-techstack)
* [email for ITS](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-10/email-for-ITS)
* [database design ](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-11/database-design)

These stories should make the kick of to the actual sprint 1 easy and comfortable and match the requirements set by the course.

## **Stanups:** 

We only managed to meet twice, because the review of this meeting was already set for the next Tuesday and we only had half a week (Thursday - Tuesday) to finish the sprint. 

* [create user stories](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-2/create-user-stories)
  * We are in contact with Hendrik Wager (who is mainly responsible for writing the protocols right now) and derived features and requirements directly from him
  * The rough User Stories were created in a miro board (link in the user story)
* [create Mockups](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-3/create-Mockups)
  * we decided to use material design as it is an established, timeless and easy to use design paradigm 
    * there is also an official design kit for material design directly from google
  * we created the mockups in figma using said official design kit
* [create a Domain model](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-4/create-a-Domain-model)
  * was also created with figma
* [creating personas](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-5/creating-personas)
  * By also talking to Hendirk Wagner and with the combined experience within the team (Konrad, Mert & Aziz are part of the Fachschaft), we created imaginary personas that show the uses cases of the site
  * was also design in figma using a template
* [create a moodboard](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-6/create-a-moodboard)
  * Since the site is going to be online for a long period of time, the current site has been active for over 20 years now, we decided on a timeless design, that should also contain elements of the FSMNI Logo
  * The moodboard was also design in Figma
* [create a Mindmap](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-7/create-a-Mindmap)
  * We sat together as a team and discussed which features we need to implement. We also considered requirements that were already given by Hendrik Wagner.
* [evaluation of techstack](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-9/evaluation-of-techstack)
  * Our main focus of the Techstack was going to be easy development and high maintainability
  * A big challenge that came up was, whether or not we are going to use a CMS (Strapi)  as our backend.
    * This would take a lot of weight from our shoulders, but it also comes with limited customizability
    * We decided for Strapi, also because it was suggested by our tutor
  * For the frontend we ended up with NextJs in combination with TailwindCSS, because the team already had experience with them.
* [email for ITS](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-10/email-for-ITS)
  * a first email was sent to the ITS containing our project plans
* [database design](https://youtrack.mni.thm.de/issue/SWTPIIWS2023G1-11/database-design)

## **Sprint Review**

We showed our artifacts created during the sprint 0 and to say the least our tutors were not really impressed. 

**User Stories:**

* The user stories should definitely be more detailed 
* they should be user oriented
  * meaning: as a user I want to ... for ...
* They have to contain a definition of done
  * with acceptance criteria
  * and test criteria

**The overall scope of the project was not enough, we should contain more features and "gimmicks".**

* it was suggested that we make the application as modular and customizable as possible so that others can use the same application for their generator as well and just have to configure it
* possible features: ChatGPT to summarize a protocol
* a user page for the individual users