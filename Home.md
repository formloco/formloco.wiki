formloco is zero to low-code project for the creation, connecting and sharing of data.

Data is represented by forms. Forms can collect and display data. Forms consist of controls, connectors and IoT widgets.

Controls, connectors and IoT widgets are put on the form canvas using the drag-n-drop studio. Textboxes, multi-selects, file upload, GPS are some of the controls that are included with the project. Things like analog or digital gauges that represent live, or near-live data are examples of IoT Widgets.

Connectors are used to connect forms to other data providers such as QuickBooks, Xero, Microsoft Business Central and many others. Connectors also have actions that allow for workflow that executes on form submission.

<u><b>formloco Usage Scenarios</b></u><br>
If you need three active forms or less, or you only need to use your forms from time-to-time, running the `FREE` plan is a good option.

If you manage lots of forms and need to get up and running fast, the `Enterprise` plan is an option. Data can be migrated to your own database in the future if required.

If you would like to run formloco on your own infrastructure, as your own system, you need to deploy three things.
1.	Angular frontend
2.	NodeJS micro services
3.	PostgreSQL database

For more information check out https://github.com/formloco/wiki/Deployment.

<u><b>Software Development Guide</b></u><br>
Customize and rebrand formloco as your own. For more information check out https://github.com/formloco/formloco/wiki/Software-Development-Guide.

<u><b>Micro Services</b></u><br>
The app uses several micro services based on area of functionality. For example, there is an API micro service, and another one for authentication, etc. For more information check out https://github.com/formloco/formloco/wiki/Micro-Services.

<u><b>Security</b></u><br>
The security model focuses on protecting your important data and the means by which it is shared and accessed. 

* Forms must be `Published` so that others can gain access.
* Forms can be `Shared` without giving access to form data stored on the cloud.
* Form data can be shared by invite only.
* `Un-Publishing` an existing form removes access to all users but the `Owner`.

All data requests sent to the API endpoints require a valid token. Tokens are obtained in one of three ways.

* Upon sign up or sign in a token is issued.
* Forms shared by link are issued a temporary token.
* Once signed in a temporary token can be issued by clicking on the `Token` button.

Each registered user `Owner`, receives a `Tenant` database that is independent from other `Tenant's`. For more information check out https://github.com/formloco/formloco/wiki/Software-Development-Guide

<u><b>Documented API</b></u><br>
When a form is published, the form itself can be shared and launched. In addition each form comes with its own unique API that can be accessed through any REST tool. The API is documented using Swagger.

<u><b>Offline IndexedDB</b></u><br>
The app communicates with a local `IndexedDB` that is automatically installed the first time run. The database consists of four data-stores: Data, Form, List and Share.

* Data - used to store data from forms when not on line.
* Form - form json used to launch forms.
* List - list json used for select and multi-select controls.
* List_Data - list data for select and multi-select controls.
* Share - shared and update form json with other users.

<u><b>Form & Data Synchronization</b></u><br>
Upon sign in, `Data, Form, List, List_Data, Share` are sync'ed to the cloud. The purpose of sync'ing is to provide backup and distribution for data and form json, here is how it works.

* Data - insert into <u>user</u> `Tenant` database, removed from local `IndexedDB`.
* Form - insert or update (if form has data) to <u>user</u> `Tenant` database.
* List - insert into <u>user</u> `Tenant` database, kept on local `IndexedDB`.
* List_Data - insert or update into <u>user</u> `Tenant` database, kept on local `IndexedDB`.
* Share - insert or update (if shared form has data) to <u>form</u> `Tenant` database.

<u><b>Sharing & Copy Link</b></u><br>
Both forms and data can be shared with other users. Forms exist in your form library and they can be shared from there. Alternatively, you can share your entire library.

When you create a share, there are two roles to choose from; `Admin` or `Reporter`. The `Admin` role grants access to the form as well as data, while `Reporter` is limited to launching the form.

Any published file can be shared by `Copy Link`. The link can be pasted into emails, slack, web pages, etc. `Copy Link` comes with optional `PIN` protection. Unique PIN’s are generated and encrypted into the form upon creation. 





