## Why?

Running this website locally from a hard drive could speed up loading times, and save bandwidth if you have slow connection. Not only the page itself loads almost instantly, fetching all required files for exporting is literally instant. (Zipping still takes some time). Other than that, downloading offline version of Generic Engines Web will let you access the app without internet connection.

There are downsides to using the offline version though. You will have to manually update (Redownload) the website with every update. Other than that, **offline version only works with Firefox**. [That's because both Chrome and Opera don't allow sending requests to fetch files, when the website is opened locally](https://imgur.com/QJ0SLto.png)

Update: As of Firefox 68.0, this is locked in Firefox as well. A workaround will be at the bottom of this page.

Update #2: Themes won't work at all in Chrome, due to the same issues that cause exporting to not work. Please, use firefox.

## How?

[Download the current master branch on Generic-Engines-Web repository.](https://github.com/PatPL/Generic-Engines-Web/archive/master.zip)

Then, unpack the folder anywhere on your device.

![](https://imgur.com/TNh5M9B.png)

In the folder, find the 'index.html' file. Open the file in Firefox to open Generic Engines Web.

![](https://imgur.com/QZ65sx6.png)

## Remember!

Local version of Generic Engines Web **WILL NOT** run in Chrome or Opera. While the site will look like it's working OK, you won't be able to export the engines. [That's because both Chrome and Opera don't allow sending requests to fetch files, when the website is opened locally](https://imgur.com/QJ0SLto.png)

Also, moving the folder or renaming any file could cause browser cache to be lost. Make sure the URL (in my example from screenshot above, `file:///C:/Users/Pat/Desktop/Generic-Engines-Web-master/index.html`) stays the same.

## Local CORS requests workaround:

### Firefox:
[StackOverflow answer](https://stackoverflow.com/questions/14092833/how-to-have-a-local-html-file-make-xhr-cross-domain-requests-in-firefox-17)

`I found the answer. You need to toggle security.fileuri.strict_origin_policy to false by in "about:config". It affects "anything that does same-origin checks, including XMLHttpRequest, XSLT, and XBL."`

### Chrome/Opera:
No workaround as far as I know. Let me know if you find any.