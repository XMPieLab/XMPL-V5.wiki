This is **XMPL-NG**. If you want **XMPL-legacy** please move please follow [the link](https://github.com/XMPieLab/XMPL-SDK/wiki/Getting-Started).

The following tutorial will take you through the basics of creating a personalized webpage with XMPL.
The tutorial uses materials that can be downloaded from [this link](https://github.com/XMPieLab/XMPL-NG/zipball/master).

The main code for getting started you can find [here](https://github.com/XMPieLab/XMPL-NG/tree/main/Getting%20Started%20Site)

# Prerequisite
As a prerequisite, you should have an XMPie Circle account and an XMPL server connected to it.
The XMPie Circle account will be used to set up a campaign on your uProduce server, and the XMPL server will be used to communicate that campaign information with the website.

# 1. Set up Personalized Data 

We'll begin with setting up a Circle project. The project will be tied to a uProduce server on which it will define a campaign to hold the project recipient list and project assets (variable images and preset texts).

The [SDK Materials](https://github.com/XMPieLab/XMPL-NG/zipball/master) folder contains sample campaign data in the "Sample Campaign" folder that you can use as an example campaign.   
Use the following steps to create a new project with the sample campaign data.

1. Log in to [Circle](https://eu2.xmcircle.com/CampaignFlow/) and create a new project (File>New).
2. Save the project (File>Save).
3. Go to the "Build" tab and click the "Connect" button to connect to campaign data.
4. A dialog box opens. Click the "2G Production" option.
5. The next dialog box asks for a uProduce connection. Select a uProduce system and account to host the project data on, and click Next.
6. In the next step choose "Upload the Plan File", and then upload the plan file to start a project with a plan. In the "Sample Campaign" folder browse to the "Sample Campaign Logic.plan" file, and click OK.

We now have a campaign set up on uProduce, with a basic plan. Now let's add to it a recipient list to be used as a data source.

1. If you just loaded the plan, the current window should be the "Library", if its not, open it (Build>Library).
2. To add a recipient data source, select "Data Source" from the window menu, and then "New Data Source". Browse and select the "Sample Recipients.xlsx" file from the "Sample Campaign" folder. The data source is now loaded. 
3. We'll now adapt it for website usage. This will provide all recipients rows with a recipient ID, and convert the text ADORs to values that may be updated in forms. To do so, click "Adapt for Web".
3. In the dialog box choose "Next". The next step will ask you to specify the format of the recipient ID. We'll use `[[First Name]].[[Last Name]]` (copy this into the text box). Click "Finish" to finalize the data source adaptation. 
4. In the Library window click "Save".

Finally, we will add some images and preset texts that we can later use on the webpage. When you define assets in uProduce, you can later show a different image or text (usually, an offering) to each recipient, based on what rule you have in the plan, or what is present in the data.

1. In the "Library" window select the "Assets" tab. The dialog box shows the asset sources list, which is now Empty. Click "New" to create a new asset source.
2. Select an asset source of type "Local" and provide it with a name, such as "Assets". Click "Save".
3. The list will now have a single "Assets" asset source. Select it by clicking its name.
4. Click the "Upload" button to upload some assets to the asset source. Browse to the "uProduce Assets.zip" file in the "Sample Campaign" folder, and click the "Save" button to upload the assets to the campaign. When you are done, you will see a list of image and text files populating the asset source files list.

You have finished creating a project and a campaign.

# 2. Download the Configuration File

After setting up the data for the Circle project, we need to download a configuration file. The file includes javascript code that defines an object that has the project connection information. The XMPL HTML tags infrastructure uses it to connect to the project data.

To download the file do the following:

1. Open the Library window for the project by clicking the "Library" button in the project's "Build" tab.
2. Select the "Website" tab in the "Library" window.
3. Click the arrow next to the "Configuration file" to download it.
![Download configuration](https://raw.githubusercontent.com/XMPieLab/XMPL-SDK/master/Images/downloadConfiguration.png)
4. Save the file as "xmpcfg.js". You will later copy it to your website root folder.

The XMPL library will use the configuration information in this file to connect the webpage to the project data, for fetching and updating variable data.

# 3. Set Up a Local Website Folder

Now we are ready to create our first website.
Create a folder on your computer, and copy the "xmpcfg.js" file from the previous step into this folder.

We will need the XMPL library code and some other relevant resources. In the [SDK Materials](https://github.com/XMPieLab/XMPL-NG/zipball/master) you will find a "Getting Started Site" folder. In it, there is a "deps" folder. Copy it to the website folder.   
"deps" folder contain jQuery and the XMPL library in "jQuery" and "xmp" folders respectively. 

# 4. Create your First Webpage

Create an 'index.html' file and paste into it the following code:

````html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <title>Sample Recipient Page</title>
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <script src="./xmpcfg.js"></script>
    <script src="./xmpl.min.js"></script>
  </head>

  <body>
    <div xmp-personalized-controller xmp-cloak>
      <h1>hello <span xmp-text="xmp.r['FirstName']"></span> <span xmp-text="xmp.r['LastName']"></span></h1>
      <div><img width="500px" xmp-image-asset="xmp.r['MyImage']"/></div>
    </div>
  </body>

</html>
````

Save it, and double-click it to load it in your default web browser. 
At first, you will see nothing. You will have to add a Recipient ID to the file URL in order to see some personalized data.    

In the address bar of the browser change "index.html" to "index.html?rid=08f72b0e5ac4e8354fea663a1021fcea" and press Enter. 
The web page should now look like this:    
![Allison](https://user-images.githubusercontent.com/55182060/114714335-afead980-9d3a-11eb-87dc-2b4e9aecb282.jpg)

You can see other personalized pages by providing a different recipient ID. Try for example
"index.html?rid=Mike.McAndrews" or "index.html?rid=758f9cedb0690145ac854431ece9c7fc"

**Congratulations!** 
You've created a personalized webpage.

# 5. Install the HTTP Server (for navigation between pages)
Some of the examples in this SDK show links that redirect to other personalized pages. The recipient ID is passed then through local storage. For this to work you will have to run the site not through double-clicking, but rather install it on an HTTP server (of your choice) and browse to the site URL. A simple method to achieve this is to use the `http-server` of nodeJS.
This entry will provide instructions on how to install it:

1. Install NodeJS - If you don't have a node, go to [https://nodejs.org/](https://nodejs.org/), download the installer, and install it.
2. Install HTTP server - Open terminal/command prompt.    
Type `npm install http-server -g`. enter. This should install the site.
3. To run the sample site via http-server, use the terminal/command prompt to get to the sample site folder, and type `http-server`. The site should now be available from the browser via `http://localhost:8080`. To stop the server when it has finished playing the sample, press Ctrl-c.


# Next
In [[Your First Personalized Page]] we will inspect the HTML file to realize how personalization is achieved.