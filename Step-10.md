### [[Previous Step|Step 9]]

# Demo

Now that we have built the solution, we'll demo it in SharePoint Online. These solutions are designed to work in SP 2013 and SharePoint Online Classic Pages only. For modern pages, you will need to use a SPFx project. Make sure you view the site in "Classic Mode".

## Copy Assets

Copy the ```assets\index.html``` & ```sp-dashboard.js``` files to the site assets 'sp-dashboard' sub-folder.

## Install the Solution

### Load the Library

_A new "Installation Required" modal is now available so you no longer have to install a solution manually._
_Wiki to be updated w/ the latest version and screenshot..._

Press F-12 to access the browser's console. Type the following into the console:

```
var s = document.createElement("script"); s.src = "/sites/dev/siteassets/sp-dashboard/sp-dashboard.js"; document.head.appendChild(s);
```

This will load our library and make the ```SPDashboard``` global variable available.

## Add WebPart to Page

Create a blank webpart page, edit it and add this webpart to it.

![add webpart](/gunjandatta/sp-dashboard/wiki/images/addWebPart.png)

After the page refreshes, edit the configuration and select the test list we created.

![webpart configuration](/gunjandatta/sp-dashboard/wiki/images/wpConfiguration.png)

Save the webpart, wait for the page to refresh and close the page to view the list data.

![view list table](/gunjandatta/sp-dashboard/wiki/images/viewListTable.png)

## Uninstall the solution

To uninstall the solution, simply run the following command below in the browser console. This will remove the SharePoint assets (list for this example).

```
WPList.Configuration.uninstall();
```

### [[Next Step|Step 11]]