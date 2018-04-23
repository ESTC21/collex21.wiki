The Collex21 system has several levels of users, each with their own permissions as related to the Annotation system.  (These permissions are managed through the Catalog21 admin interface.) 

In the ESTC21 ecosystem there are 4 user roles defined as follows:

* Admin
* Bibliographer
* Scholar
* User

As currently configured, users with the role **Admin** and **Bibliographer** share the same permissions.  These permissions can be modified via the admin interface.  They are:

* Can search solr indexes.
* Can add annotations to solr indexes.
* Can add feedback on annotations submitted by scholars.
* Can Review, Approve or Disapprove the contributions (annotations) submitted by scholars.
* Annotations added by admin or bibliographer are self approved.

Users with role Scholar:

* Can search solr indexes.
* Can add annotations to solr indexes.
* Can add feedback on annotations submitted by other scholars.
* Can see annotation feedback history.

Users with role User (Read-only Access):

* Can search solr indexes.
* Can see annotation history.
* Cannot contribute to solr indexes.
* Cannot add feedback to solr indexes.

### **Review Contributions**

As an admin, you are able to review annotations by other users and decide whether or not to approve them. On the right side of the screen, next to the **Search** tab, click on the link to **Review User Contributions**. You will see a list of all available annotations. Click on the **Review Button** at the bottom of the record and you will get a popup window. Here, you can provide any feedback on the annotation and then select **Approve** or **Disapprove**. Approved annotations will become part of the SOLR index. 