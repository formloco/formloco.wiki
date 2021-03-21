<u><b>Offline IndexedDB</b></u><br>
The app communicates with a local `IndexedDB` that is automatically installed the first time run. The database consists of four data-stores: Data, Form, List and Share.

* Data - used to store data from forms when not on line.
* Form - form json used to launch forms.
* List - list json used for select and multi-select controls.
* List_Data - list data for select and multi-select controls.
* Share - shared and update form json with other users.

<u><b>Publish Form</b></u><br>
Forms are stored locally in IndexedDB until they are published at which point the form structure is copied to the cloud. Forms can be un-published which will prevent the form from being acceessed by other users. When a form is un-published the form structure along with any data relating to the form is kept on the cloud.

<u><b>Form & Data Synchronization</b></u><br>
Upon sign in, `Data, Form, List, List_Data, Share` are sync'ed to the cloud. The purpose of sync'ing is to provide backup and distribution for data and form json, here is how it works.

* Data - insert into <u>user</u> `Tenant` database, removed from local `IndexedDB`.
* Form - insert or update (if form has data) to <u>user</u> `Tenant` database.
* List - insert into <u>user</u> `Tenant` database, kept on local `IndexedDB`.
* List_Data - insert or update into <u>user</u> `Tenant` database, kept on local `IndexedDB`.
* Share - insert or update (if shared form has data) to <u>form</u> `Tenant` database.








