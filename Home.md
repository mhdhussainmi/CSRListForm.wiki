## INTRODUCTION
In this article, we will see how to combine several techniques such as Client-Side Rendering (CSR) and PowerShell to develop/deploy SharePoint lists, customize their layout and automate the deployment of supporting artefacts such as CSS and JS files for SharePoint 2013. This has been tested in SharePoint 2019.

![](https://github.com/mhdhussainmi/CSRListForm/blob/main/Images/1.png)

## BASIC IDEA OF IMPLEMENTATION
Imagine you have a customer who is not happy with the way the UI of the OOB List forms looks and needs customization. Generally, OOB forms have the following attributes as mentioned below. 
1. The layout is vertical in nature.
2. It considers only one key/value pair for each row and is linear in style.
3. Version history link is missing.
4. Author/Editor and other item-level information is missing or not prominent.

The customer says they have several lists to be created in several site collections in a single deployment and the layout of the OOB List forms to be modified into a more horizontal approach by dividing metadata columns into the top of the page, then displaying the Note fields followed by Pictures fields. Below that, they would like to see the list of attachments or the ability to upload attachments (depending upon whether they are in newform.aspx or displayform.aspx). Lastly, the footer must contain the item information. 
In this article, we will see how to develop Generic UI Templates and apply them on an OOB form of a List Item within a SharePoint List. It will have the following attributes as mentioned below.
1. The layout is horizontal in nature.
2. It considers two key/value pairs per row for all metadata fields and is available in the header of the page.
3. It considers a single row for Picture & Note Fields since they occupy a large space of the Body.
4. Version history link is included.
5. Author/Editor and other item-level information is available in the footer.
6. Attachments functionality is achieved even in the Newform.aspx by making modifications using JavaScript & jQuery.

Below is the OOB Layout of DisplayForm.aspx of a SharePoint List Item.
Image1

## SUPPORTING ENVIRONMENT
CSR-JSLink is compatible with SharePoint On-Prem (2013,2016 and 2019) and SharePoint Online. In SharePoint Online CSR-JSLink works only when List experience is set to Classic Experience. List Experience can be changed in List Settings -> Advance Settings page.

##TECHNICAL PROCESS
For this article, we will consider having a SharePoint List with most of the OOB (Out-of-the-box) data types, apply a custom layout using custom JSLink, CSS files and supporting libraries such as jQuery and Bootstrap to all the forms of the SharePoint list such as NewForm.aspx, EditForm.aspx and DisplayForm.aspx. We will then deploy the artefacts to a SharePoint site master page gallery using a PowerShell script.
The following artefacts will be developed to achieve the above.

* Create and open a folder in Visual Code
* Create Generic JSLink files for all forms of CSRListForms list
* Create a CSS File for achieving the custom layout
* Add external resources/libraries to the folder
* Create PowerShell script 

Below is an idea of the steps involved and the technical process that is followed to achieve the result.
* Create JavaScript display templates and access the SharePoint Context objects using CSR (Client-Side Rendering) techniques. Access the SharePoint fields and default rendering controls and transform them into multiple arrays. Load all external references such as a JQuery and Bootstrap. 
* Create HTML row templates for Metadata, Body, Picture, Attachments and Footer section. Generate the custom form layout using the row templates and the multiple arrays using JQuery and Bootstrap by performing all field and data transformations.
* Create Package folders and place all deployment artefacts. Use SharePoint PowerShell commands to automate the deployment of artefacts to the Master page gallery of the target Site Collections and apply JSLink & Render Mode properties of the ListFormWebpart in all forms. 
![](https://github.com/mhdhussainmi/CSRListForm/blob/main/Images/2.png)

## WHAT IS JSLINK? 
JSLink is an easy way to attach a JavaScript file to a SharePoint object or in plain language it allows you to upgrade and make your SharePoint Site better. The script can be non-CSR, e.g. jQuery, Knockout.js, etc. Below are some of the highlights.
JSLINK HIGHLIGHTS
* JSLink property was added to the following SharePoint objects in SharePoint 2013: 
1. SPContentType
2. SPField
3. SPForm
4. SPView
5. XsltListViewWebPart
6. ListFormWebPart
* It is deployed to the Master Page Gallery of your SharePoint site with a set of pre-defined content types and once done, it can be accessed from any of the above.
* It is very convenient to use JSLink in conjunction with CSR because the CSR script gets the ability to "travel" wherever the JSLink is referred. 
* An interesting detail is that you can deploy several scripts at once using the JSLink property. Just separate them with the "|" character (the pipe symbol). This is a very good way to include your CSR dependencies along with the main script. Below is an example of how this can be set for a ListFormWebPart.
![](https://github.com/mhdhussainmi/CSRListForm/blob/main/Images/3.png)

## WHAT ARE THE AVAILABLE PAGE RENDER MODES FOR JSLINK FILES?
JSLink files are self-executing JavaScript files and below are the render modes available for a ListFormWebPart of a page such as NewForm.aspx, EditForm.aspx and DisplayForm.aspx within a SharePoint List.

![](https://github.com/mhdhussainmi/CSRListForm/blob/main/Images/4.png)

A short explanation of each mode is shown below.

![](https://github.com/mhdhussainmi/CSRListForm/blob/main/Images/5.png)

## WHAT IS A CLIENT-SIDE RENDERING (aka CSR)? 
Client-Side Rendering (CSR) was introduced in SharePoint 2013 as an alternative to XSLT to achieve conditional formatting on List Views. CSR provides developers the ability to turn their focus on UI Rendering and modify only a specific area of a SharePoint List through a UI templating technique in JSLink. It also eliminates the burdens of using XSLT formatting which requires in-depth knowledge of working with XSL and some complicated debugging. Below mentioned are highlights that a developer can achieve using CSR.
1. Using CSR, a developer can modify 4 areas of a SharePoint List 
* Fields 
* Item
* Header
* Footer
2. There are 4 specific form fields modifications such as 
* NewForm
* EditForm
* DisplayForm
* List View
3. Further, customizations can be applied using the PreRender and PostRender methods.
4. JavaScript, JQuery, CSOM, Bootstrap, etc. can be used to transform the UI rendering.
5. A developer can modify only specific areas and retain functionalities of unmodified areas such as loading form data, saving, validation, ribbon integration, etc.
6. CSR can be introduced to the SharePoint List forms by modifying the ListFormWebPart Properties and applying it using the Editor Pane. 
To start from scratch on this topic, it is recommended to acquaint with the in-depth knowledge from the series of articles written by Andrei Markeev and Muawiyah Shannak that can be found in the references section. The focus of this article is to only highlight how to customize OOB list forms and apply a custom form layout using CSR/JSLink and deploying them to “1 to many” target lists on “1 to many” target site collections in a single deployment for SharePoint.
Here is an interpretation of how JSLink can be introduced to a SharePoint List coupled with CSR.

![](https://github.com/mhdhussainmi/CSRListForm/blob/main/Images/6.png)

## WHAT IS POWERSHELL? 
PowerShell needs no new introduction but for anyone who is starting afresh in the industry, to explain in simple words, it is an object-oriented automation engine and scripting language with an interactive command-line shell that Microsoft developed to help IT professionals configure systems and automate administrative tasks. The basic components of PowerShell are as mentioned below.

![](https://github.com/mhdhussainmi/CSRListForm/blob/main/Images/7.png)

## TECHNOLOGY STACK
Below is the technology stack that has been used to create the reusable package.

![](https://github.com/mhdhussainmi/CSRListForm/blob/main/Images/8.png)

## CREATE GENERIC JSLINK FILES
### About CSR
Now, when the user opens an item it should render our custom UI rather than the default UI. In order to achieve this, let us first create a JavaScript override file. 
The anonymous function above is creating our override object. This object takes the following properties.

* Group
* Item
* View
* Header
* Body
* Footer
* Fields
* OnPreRender
* OnPostRender

### How to render Attachment field.
As SharePoint doesn’t provide any control for an attachment, we must extract the control HTML before it renders and inject the extracted HTML after the page is rendered. For this process, we have to override OnPreRender and OnPostRender methods. With the help of these events, we can perform an action before/after rendering the view. OnPreRender/OnPostRender accepts either a function or an array of them. All provided functions will be executed whenever an event is fired.
* OnPreRender - AlterDefaultViewBeforeRender
This event fires before rendering the view. In (a) OnPreRender method we are calling a method AlterDefaultViewBeforeRender where attachment field HTML is extracted and assigned to a variable. 
* OnPostRender – AlterDefaultViewAfterRender
This event fires after rendering the view. In (b) OnPostRender we are calling a method AlterDefaultViewAfterRender where we are injecting the copied HTML in our predefined placeholder within custom UI.

![](https://github.com/mhdhussainmi/CSRListForm/blob/main/Images/9.png)

Steps involved rendering custom UI as below
1. Fetch the Fields enabled in the "All Items" List View in an array.
2. Get the Context Fields and separate them into arrays (based on field type) that help build the Custom Form Layout
3. Use the ListView fields array (from step 1) and then separate the unnecessary fields from the array created in step 2.
4. Generate the View function that will create the custom form layout.

### Fetch the Fields enabled in the "All Items" List View in an array.
Create a method to fetch the fields from the All Items list view using RESTApi

![](https://github.com/mhdhussainmi/CSRListForm/blob/main/Images/10.png)

### Categorize current context field by the type

![](https://github.com/mhdhussainmi/CSRListForm/blob/main/Images/11.png)

### Filter unneccessary fields  

![](https://github.com/mhdhussainmi/CSRListForm/blob/main/Images/12.png)

### Create HTML and bind the control from filtered fields

![](https://github.com/mhdhussainmi/CSRListForm/blob/main/Images/13.png)

## CREATE CUSTOM CSS FILE
Create and add a CSS file named “csr.sharepoint.list.forms.css” to the Artefacts folder within our Visual Code. Add the below CSS code which helps us achieve the generic layout. This code is just my way of arranging the layout, it can be modified/extended as per your needs.

![](https://github.com/mhdhussainmi/CSRListForm/blob/main/Images/14.png)

## ADD EXTERNAL RESOURCE FILES
We have a set of external resources which we need to load as supporting files to achieve the custom layout. Bootstrap CSS, JS files, jQuery files are some of them that we need to load onto the SharePoint list forms for the CSRListForms list. Add the following files into the Artefacts folder of the Visual Code as shown below.

![](https://github.com/mhdhussainmi/CSRListForm/blob/main/Images/15.png)

## ADD DEPLOYMENT FILES
Add the following files to the Assets folder within our Visual Code solution. 

![](https://github.com/mhdhussainmi/CSRListForm/blob/main/Images/16.png)

**Note**: The code below is self-explanatory and has comments respectively for all the forms. 

### ListFormWebPartsToUpdate.csv
Add entries of your desired target lists and site collection URLs as shown below.

![](https://github.com/mhdhussainmi/CSRListForm/blob/main/Images/17.png)

### Upload Arefacts and UpdateJSLinkForAllForms using PowerShell

![](https://github.com/mhdhussainmi/CSRListForm/blob/main/Images/18.png)

### PowerShell method to upload all arefacts. 

![](https://github.com/mhdhussainmi/CSRListForm/blob/main/Images/19.png)

### PowerShell method to update JSLink in New/Edit/Display form

![](https://github.com/mhdhussainmi/CSRListForm/blob/main/Images/20.png)

Our final folder structure in the Visual Code solution must be as shown below.

![](https://github.com/mhdhussainmi/CSRListForm/blob/main/Images/21.png)

## TEST THE PACKAGE
Go to the Assets folder.  Right-click the “**UpdateJSLinkForAllForms.ps1**” and choose the Run with Powershell option as shown below.

![](https://github.com/mhdhussainmi/CSRListForm/blob/main/Images/22.png)

This will upload all the files from the Artefacts folder to the respective site collection’s master page gallery and set their appropriate content type such as Design file or Javascript Display Template.
Once done, it will then configure the ListFormWebpart properties for all the List forms such as NewForm.aspx, DisplayForm.aspx and EditForm.aspx of the CSRListForms List as shown below.

![](https://github.com/mhdhussainmi/CSRListForm/blob/main/Images/23.png)

This completes the deployment process. The application is now ready to use.

## TEST YOUR APPLICATION
The CSRListForms list ….

![](https://github.com/mhdhussainmi/CSRListForm/blob/main/Images/24.png)

## SUMMARY
We have achieved the following through this Project.
1. Develop configurable/automated PowerShell scripts to 
   * Upload deployment artefacts of “1 to many” target site collections in a single deployment.
   * Update the ListFormWebpart properties of “1 to many” target SharePoint lists across different site collections in a single deployment.
2. Develop a custom attachments module in order to ensure the Attachments functionality works like the OOB attachments functionality specifically on the NewForm.aspx and EditForm.aspx.
3. Dynamically load external references (jQuery & Bootstrap) in the JavaScript display templates to achieve the Generic CSR UI Layout.

## REFERENCES
* https://www.codeproject.com/Articles/620110/SharePoint-Client-Side-Rendering-List-Views
* https://code.msdn.microsoft.com/office/Client-side-rendering-JS-2ed3538a

