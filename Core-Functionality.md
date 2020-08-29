## A summary of key features for the FamSpace MVP
_As of 8/27/20 Team Sync_

* Login
    * email
    * password
* Signup
    * firstName
        * .trim()
    * lastName
        * .trim()
    * email
        *  validate using existing email REGEX
        * dedupe on email
    * username
        * .trim()
    * birthday
        * storage vs. display may differ
* Content Feed
    * post photos
    * comment
* Individual Post
    * caption
        * user
        * date posted
    * full sized image
    * comments sorts DESC by createdTS
* User Dashboards: 
    * ingest a bunch of these guys: https://randomuser.me/
    * user icon consists of initials with random color background or randomuser image
    * Front-Facing User Dashboard (more streamlined)
        * contact information
        * familial relationship dropdown
    * Self-Facing User Dashboard (more interactive/more content)
        * ~~"favorite" photos~~ Favorite photo features have been iceboxed
        * edit options for contact info fields
* Upcoming Events Dashboard
    * ~~subdivided by event type (birthday, anniversary)~~ MVP will consist only of birthdays
    * show tiles for events within the next 30 days
    * accordion menu