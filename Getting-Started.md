# Getting Started

To setup the framework you will require the following:
* A server (local or hosted) that supports PHP 7+
* PHP and MySQL knowledge
* General web technologies experience & knowledge
* A Computer :D 

## Step 1: Download & Uncompress (usually the latest stable release)

_It is not recommended to download from the Master Repository because there will be untested/unfinished features._

## Step 2: Upload Content Of Code Folder To Server

_Make sure all .htaccess files are copied over_

_All .htaccess file locations (root meaning the code folder):_
* root/
* root/public

## Step 3: Update The .htaccess File In root/public To Reflect The Following

_If you didn't upload the contents of the code folder onto the servers root (root meaning the folder your website URL points to) folder then do the following:_

\#RewriteBase should say

\#RewriteBase /folderName/public/

_If you did upload the contents of the code folder onto the servers root (root meaning the folder your website URL points to) folder then do the following:_

\#RewriteBase should say

\#RewriteBase /public/