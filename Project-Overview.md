'Voxpop' (short form of Vox Populi or _the voice of the people_) is a Django based application that will allow a forum (such as a debate or stream viewerbase) to post or upvote questions. The application can be set up either as a moderated forum, i.e. questions must be approved by a moderator before they can be voted upon, or a free-for-all uncensored forum where every questions is listed. Hopefully we can implement a hybrid system, where questions are sanizited to some extend before they are listed.

Ideally we won't use Django's build in webserver to render the application, unless it is used for local easy testing of functionality, but rather it will function as REST API (possibly using Django Ninja) which can be embedded into an arbitrary website using JavaScript / TypeScript.

We intend to use PostgreSQL as the backend Database as well as a server-sent event system for updating the view when new questions are listed, rankings have changed et cetera.

---

A voxpop can be "attached" to any event by means of a shared key or ID. 
Questions can then be fetched, posted and voted upon according to ID from the django application.
A voxpop can be set up to require authentication and as an anonymous service.

Work in progress ER diagram:


![voxpop](https://user-images.githubusercontent.com/130657020/233331357-5b5d92bc-3e19-4d12-ab08-c4d3ee8bc84f.jpeg)
