This is **XMPL-NG**. If you want **XMPL-legacy** please move please follow [the link](https://github.com/XMPieLab/XMPL-SDK/wiki/Your-First-Personalized-Page).

In this entry we will look into a basic personalized page. To set it up review the [[Getting Started]] entry. The webpage can be also found [here](https://github.com/XMPieLab/XMPL-NG/blob/main/Getting%20Started%20Site/index.html).

The webpage displays a single image and text. The actual image and text displayed are determined by the rid parameter passed at the browser URL. 
Let's turn to the page source.

**Note:** You are currently viewing the XMPL-NG wiki. If you wish to visit the XMPL-Legacy wiki, click [here](https://github.com/XMPieLab/XMPL-SDK/wiki/Your-First-Personalized-Page).

# The Header

The header for the page looks like this:

````html
<head>
    <meta charset="utf-8">
    <title>Sample Recipient Page</title>
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <script src="./xmpcfg.js"></script>
    <script src="./xmpl.min.js"></script>
  </head>
````
The link tag in the header contains a reference to the XPML library and XMPL config file. It is necessary to define the files in the <head> tag.

# The Body

The body contains the template definition of the personalized site. Each recipient will view a different HTML page based on the PURL through which they get to the site.

Let's review the basic webpage body:
````html
<body>
    <div xmp-personalized-controller xmp-cloak>
      <h1>hello <span xmp-text="xmp.r['FirstName']"></span> <span xmp-text="xmp.r['LastName']"></span></h1>
      <div><img width="500px" xmp-image-asset="xmp.r['MyImage']"/></div>
    </div>
  </body>
.....
````

## The Controller Tag

To use XMPL library you must defines `xmp-personalized-controller` or `xmp-anonymous-controller`.
- `xmp-personalized-controller` - for personalized webpages where the personalization content is set up by the URL, which contains the recipient ID.
- `xmp-anonymous-controller` - for pages that may not contain personalization initially, but may at a later stage. An example of this is a registration page, where the webpage viewer is not initially a recipient, but only becomes one once the registration form is submitted.

In this example, we are using `xmp-personalized-controller`, and in accordance, the URL for accessing the webpage would be  `index.html?rid=XXXXX`, where XXXXX stands for a recipient ID, e.g. `index.html?rid=Jane.Jones`

The `xmp-personalized-controller` or `xmp-anonymous-controller` tag can be placed at the top-level element of the HTML body, or somewhere else. It should encapsulate any XMPL tags.

The div also defines another attribute `xmp-cloak`. This tag hides its content until the XMPie recipient data is ready. It is good practice to use it to hide any personalized content until it is ready.

## Personalization

Actual personalization occurs in the contents of the topmost div:

````html
<h1>hello <span xmp-text="xmp.r['FirstName']"></span> <span xmp-text="xmp.r['LastName']"></span></h1>
````
To show text inside page you can use the attribute `xmp-text`.

Note the `xmp-text="xmp.r['FirstName']"` ` xmp-text="xmp.r['LastName']"`. This form of writing retrieves the literal value of the respective ADOR for the recipient, in this example `FirstName` and `LastName`. As a result we will see `hello Jane Jones`, for example, if the recipient id is `Jane.Jones`.

You can use these forms with any ADOR to retrieve its literal value regardless of the ADOR type:
* xmp.r.ador
* xmp.r['ador']
* xmp['r']['ador']
* xmp['r'].ador

The `xmp.r` prefix means that the ADOR value is read from the recipient data. 
The next div shows an image ADOR:

````html
<div><img width="500px" xmp-image-asset="xmp.r['MyImage']"/></div>
````

The `MyImage` ADOR is used as the value of an `xmp-image-asset` attribute of an image. What this attribute does is take the asset matching the ADOR for the recipient and set it as the `img` tag source, providing a personalized image. This works only with Image ADORs.

`xmp-image-asset` is used specifically for assets that are hosted on the uProduce server.

##Scripts

The head of the html contains references to scripts used by the webpage:

````html
<head>
    <script src="./xmpcfg.js"></script>
    <script src="./xmpl.min.js"></script>
  </head>
````

The first link includes the xmpcfg.js file that we downloaded from the Circle. This file includes the connection data for the project. XMPL uses it to connect to the XMPL server, and fetch the particular project data.
The second link includes the XMPL javascript code. This script defines the directives (HTML tags and attributes).

You are done!

Continue to [[Webpage Personalization]] to learn about more options to personalize the webpage, or to [[XMPL Library Infrastructure]] to learn about what xmp.min.js includes and what is in the xmpcfg.js file.