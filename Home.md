To search for files within jar files there is a nice utility :
https://github.com/eurozulu/Findclass/tree/master/dist


NOTES:
#1	Reactstrap / MDBootstrap looks to be a good UI library.
			              ( Ref : https://dev.to/a_reiterer/5-ui-libraries-to-use-with-react-3mfh )
#2	

DEVELOPMENT NOTES:
#1	To install bootstrap:
			               npm install bootstrap
#2


My Learnings with questions and answers:
#1	what is routing ?
			               It is used for SPA where on click of links you don’t want entire page to refresh .

#2	what is difference between ‘npm install –save’ Vs  ‘npm install –save-dev’?
			               If you need to install packages to be used only for as an example say testing – then you will use the option
‘save-dev’ .
If the package is required at runtime example – router then you will use ONLY -save .
npm install router --save

This will then show up in ‘package.json’ here:
"dependencies": {
   ...
   "router": "^2.17.1"
}

			              If the package is required only during tests ( jest ) then you will use:
npm install jest --save-dev

Then it will  show up in package.json here:
"devDependencies": {
    ...
    "jest": "^2.5.2",
}

#3	what is difference between ‘npm install’ Vs  ‘npm install –save’?
Now after npm version 5 there is no difference.
Prior to version 5 if you ran only :
npm install router 

Then – though node will install / pull specified dependency it will NOT update the package.json.
Now after node version 5 it will update the package.json with specified dependency.

#4	what does ‘npm start’ do ?
Xxx

#5	what are some good CSS for React ( like Bootstrap for normal web pages without React )
Bootstrap is definitely good and useful 
Reactstrap – this is what I am playing with




DEVELOPMENT QUESTIONS:
#1	How do we check if browser got refreshed ( not through code ) but more to check if by using react we have achieved to not refresh the dom?

