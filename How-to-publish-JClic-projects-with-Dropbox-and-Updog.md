This document explains how to publish your JClic projects in HTML5 format using your current [Dropbox](https://db.tt/nhYlxDNI) account and the [Updog](https://updog.co) service.

### Notice
JClic has no relationship with Dropbox or UpDog. After evaluating various web publishing solutions, we have found that Dropbox + UpDog can be one of the most simplest and economical options (it's free if you only need one website). We cannot guarantee the continuity of this services over time.

### Previous requirements
- Have an updated version of [JClic Author](http://clic.xtec.cat/es/jclic/download.htm) installed on a computer running Linux, Mac or Windows.
- Have a Dropbox account synchronized on the computer. If you do not have a Dropbox account, use [this link](https://db.tt/nhYlxDNI) to claim one for free.

### Activation of the Updog service
UpDog is a free service that allows you to publish your Dropbox files, making them accessible to any computer or device connected to the Internet.
To activate the service:
- Visit https://updog.co and log-in with your Dropbox account.
- When you log in for the first time, you will be asked for permission to link your Dropbox account to Updog. This does not imply giving Updog full access to all your Dropbox files, but only to those in the `Apps/Updog` folder. Click on **Allow**.
- Click on **Create new site**.
- Next, you must provide a name for your web site, which will have an address like `http://sitename.updog.co`. It's convenient to choose an appropriate name, since it will be part of the final address of your website and **cannot be changed** once chosen. Leave blank the *Domain* field, used only if you decide to register your own Internet domain.
- Once activated, you will have a new folder on your computer, located in `Dropbox/Apps/updog/sitename`. All files placed on this folder will be automatically published on the Internet.
- The free Updog account only allows to create a single website. If you need to host multiple sites, try to upgrade to a "Pro" account.

## Publishing the JClic project on the Internet
- Start JClic Author, open the project you want to publish and go to **Tools - New: Export to SCORM and HTML5**. It is recommended to uncheck the _Export also other projects in the current folder_ option.
- This will generate a `JClic/export/projectname` folder, containing all the files needed to view the activities. Drag or copy this folder into `Dropbox/Apps/updog/sitename` and wait for Dropbox to sync its content.
- From now on you can access your project from any computer or device connected to the Internet with the URL:
`https://sitename.updog.co/projectname`

## Embed the project in a blog or website
If you have a blog or website, you can play the activities embedded on it by writing a line of HTML code like:

`<iframe src="https://sitename.updog.co/projectname" width="100%" height="700" allowFullScreen="true"></iframe>`

You can play with the `width` and `height` values until you get the desired size. In the example, the HTML5 player will occupy all the available width and will have an height of 700 pixels.

To add more projects to your site just export them to HTML5 with JClic Author, drag the resulting folder from `JClic/export` to `Dropbox/updog/sitename` and wait for the folder to be synchronized. Actually, the only limit is the capacity of your Dropbox account.

Soon we'll explain how to create a homepage of your site that will act as a index of the published projects, making it easier to share them on blogs, educational platforms and social networks.
