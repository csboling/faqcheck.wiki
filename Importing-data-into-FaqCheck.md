FaqCheck is configured to automatically check its configured feeds for new data every 2 weeks by default. If you are signed in, you can instead manually initiate an import from one of these feeds or add a new feed.

To import agency information or edit existing data, you need to sign in. The sign-in process should be configured according to the needs of your organization as described in the [setup page](https://github.com/csboling/faqcheck/wiki/Setting-up-FaqCheck#integrating-with-microsoft). When you click "Sign in" in the top bar, you should be redirected to your login provider (Microsoft, for example) to sign in with that account using your existing credentials for signing in to Outlook / Sharepoint / etc. If you've been granted access to make changes to the FaqCheck application, you should be redirected back to FaqCheck and see your email address in the top bar.

After signing in, some new options are available.

- On the "Browse Facilities" page, you can click "Edit" to make changes to an existing entry and click "Save" to persist your changes or "Cancel" to discard them.

- At the top or bottom of each page of results there is an "Import Facilities" button, which can be used to configure or add feeds for FaqCheck to pull data from.

When you click Import Facilities, you can pick the type of feed from a dropdown. This is often a spreadsheet hosted on a cloud service like Sharepoint or uploaded from your computer. Some organizations also have other options for pulling agency/facility data from an existing data source or website. If you are interested in another type of connector, please contact @csboling.

Upon selecting "Microsoft Sharepoint", FaqCheck will scan your organization's SharePoint directory to list known folders. You can click the names of folders to expand them in order to browse to the desired spreadsheet. Files with the .xlsx file extension will have an "Import" button next to them, which you can click to ask FaqCheck to attempt to process data from that source. Spreadsheets are expected to be in a particular column format and to represent information like operating hours in a particular way -- you can "Export .csv" from the main "Browse Facilities" page to get an example of the expected data format.

Facilities that are successfully processed from the data source will show up in an editable form for review. There may be more than one page worth of data if you expand the "Pages" section. You can also click the wrench icon to configure how frequently FaqCheck will automatically re-attempt the import, or to import all listed data that passes validation now.

Some fields may be marked with red text indicating that the date from the spreadsheet or other data source couldn't be understood.

Some entries may be marked with a yellow warning icon indicating that the name of the facility is the same as one already stored in the database. Facility names in FaqCheck should be unique -- saving a facility with an identical name to an existing facility will overwrite all the fields associated with that entry with the new values.

Once you've saved some entries or run an automatic import, new entries should show up on the "Browse Facilities" page and be searchable via the web or chatbot interfaces.