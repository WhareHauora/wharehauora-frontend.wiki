### CSS

* CSS is written in **Sass** (scss).
* **Autoprefixer** is used for all CSS3 browser prefixes, set for compatibility 3 versions back.
* CSS is pre-processed by **Prepros** app (_config file is included as prepros-6.config_).
* CSS is output in expanded format with comments. Please compress CSS for production.
* Admin page tables are not coded to be responsive to mobile. It's expected admins/janitors will be on larger screens.

### Modal Demos

* "Assign Sensor" modal can be demoed by clicking the first "assign to room" button in alert box on dashboard-alert.html.
* Edit Whare, New Whare, Edit Room, and New Room modals can all be demoed from rooms.html. 
* Add Whānau modal can be demoed on whanau.html.
* "Edit room type" modal is demoed from "Living Space" edit icon on admin-room-types.html.
* "Edit user" modal demoed from first user edit icon on admin-users.html.
* "Delete confirm" modal demoes from "Living Space" delete icon on admin-room-types.html AND from the "remove room type" link within the edit modal.

### Not included by Benek:

* No form validation script is included. Please add your own as required. Your client-side validation should add class `error` to the parent `li` of any form field with an error.
* No javascript as been added to close or dismiss alert cards. The close action (x icon) should simply hide the card for this page view or this user session. The dismiss action should hide the alert forever (use a cookie?).
* I haven't included javascript to generate the historic temp/humidity graph on room detail page because this is too tied into your backend data source for me to try to generate effectively. I have included only a placeholder image in my template to demonstrate the responsive sizing. I recommend using something like **chart.js**. Please put your graph inside `.graph > .scroller` and do your best to match style of graph and tooltips to those I've designed. Graph should scale horizontally to fit container width.
* I have not, and probably will not, provide code for the system emails as designed in UI design. These can all follow the same simple template.

### Illustrations

All illustrations are placeholders and will be replaced once Josh is done producing our custom illustrations.

### Differences from Interaction Styleguides:

For items in the pattern library or front-end templates that differ in design from my interaction styleguides, please give preferences to the front-end code version. I have made slight changes/improvements in the front-end code for items like:

* sensor number pill
* loading animation style
* sensor error list on mobile
