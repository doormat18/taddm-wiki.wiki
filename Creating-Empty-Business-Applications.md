**Note**: This applies to TADDM 7.3 only.

You may have the need to create empty business applications in TADDM. The only way to accomplish this in TADDM is through the API. Provided is a simple web page to make this easier.

1.  Download the [CreateApplication.html](https://github.com/doormat18/taddm-wiki/blob/master/CreateApplication.html) file.
2.  Edit the file and change taddm.ibm.com to match the server name in your TADDM environment.
3.  Important! This will not work unless you deploy this web page to a TADDM server. Use the instructions in [Adding Static Web Pages to Web Server](/developerworks/community/wikis/home/wiki/Tivoli%20Application%20Dependency%20Discovery%20Manager/page/Adding%20Static%20Web%20Pages%20to%20Web%20Server) to deploy the web page.
4.  Open a browser and browse the location where you deployed the web page. (e.g. http://taddm.ibm.com:9430/CreateApplication/CreateApplication.html)
5.  In the text area you will see 3 fields with CHANGEME as the values. Set all three to the application name you want to create.  
    ![](https://github.com/doormat18/taddm-wiki/blob/master/create-app-before.JPG)
6.  Click "Send Via PUT" button.
7.  You will be prompted for your TADDM account.
8.  The GUID of the created business application will appear in the Server-Response section once it is created successfully.  
    ![](https://github.com/doormat18/taddm-wiki/blob/master/create-app-after.JPG)