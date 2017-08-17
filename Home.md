Welcome to the Mobile-App wiki!

types of mobile app:
1. native-native language like android runs under shell of android os, for rich user experience like game
2.hybrid-simple web app runs under web views(like in chrome, safari) cordova provides web view, easier to develop,
->progressive web app
should run within browser(in responsive way) as well as mobile
cordova-to build and deploy using node.js(npm)
Cordova creates APK/IPA extensions for android/iphone
cordova- helps to build/deploy, creates package, APK/IPA to inetract with OS by using corodva commands
ionic: on top of cordova-it will give the framework to develop, build and deploy using cordova, creates APK/IPA as well as web bundles
folder structure in mobile app:

hooks: befor build, to peform some task
plateform: windows, ios ,browser etc
res: for icons
www: Code to be added here
npm: package manager
splash screens: cordova default screens
C:\Users\BSarmah\Desktop\softwareSkill\Mobile App Development\Android Project Code\MobileApp\GeoApp: This is the root folder and everything has to be performed from root folder 
C:\Users\BSarmah\Desktop\softwareSkill\Mobile App Development\Android Project Code\MobileApp\GeoApp\platforms\browser\www: in this folder the index.html has to be changed
http://localhost:8000/browser/www/
cordova -v - to see the cordova version
cordova create geoApp -to create the App
cordova platform add browser - to add plateform
cordova serve - to start server
