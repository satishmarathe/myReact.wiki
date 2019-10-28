api fetch should be done in 'componentDidMount' why ?
'componentDidMount' is called immediately **AFTER ** _the component is mounted_.
the component **MUST** be mounted **_BEFORE we call setState_**
Since the component is mounted before we reach this step we can safely setstate in this method.

what is error boundary ?
one component can render multiple child components and those in turn can render their children 


'flux' is used for 'unidirectional' data flow 
this is NOT 2 way .
it is more of a pattern rather than a library .
Popular alternatives to 'flux' is 'Redux' 
( he also stated that it is being used for state management ! ? ) 



why 'react router' ?
if you need multiple pages / views 
your app does not need to go to server 
this means page transitions are instantaneous 

why node ?
it allows us to run js on server 
node includes npm 
npm includes huge number of useful libraries
it is like a repo and dependency manager 
package manager like maven in java - npm's role is the same for java script 

what is babel ?
it 'transpiles' new js in our code into a format that is acceptable on all browsers that yet do not support modern js syntax.
NOTE : in react we use JSX 
Browsers cannot handle JSX 
Babel will transform / convert JSX into javascript that browsers can run !
So JSX is abstraction over plain old js 
JSX is easier to write 

javascript history ?
1997			ES1				first release
2009			ES5
2015			ES2015			huge release with ground breaking changes 
2016			ES2016			small release 
2017			ES2017			Async/Await
2018			ES2018			Rest/Spread dynamic imports

why webpack ?
it is a bundler which will bundle styles images etc 
no need to configure webpack when we use 'create'react-app' since this app uses webpack !

why eslint ?
like checkstyle and pmd 


vscode tricks :
File >> Preferences >> Settings >> 
Search for 'formatOnSave' 
You will get a checkbox for this setting 
make sure this setting is checked

now everytime we save - prettier will autoformat our code !

add es6linter as a part of vscode extensions to check code quality 


details about 'package.json' :
it is the configuration file for our project 
it has one attribute in it : "private" : true / false 
setting it to true ( private = true ) ensures that we dont publish our app to npm 

we also have a section called 'dependencies' 
this defines our project dependencies 

one of the dependencies would be 'react-scripts' 
the react-scripts contains configurations for various tools like 'babel' 'webpack' 'eslint' etc 

so when we use 'create-react-app' we do not have to do any of this since all of this comes bundled together with this app.
Otherwise we would have had to do all of this setup

so this is a nice starting point 
create-react-app is also called CRA in many forums !

'scripts' 
this section is where useful scripts are specified 
we can even roll up our own scripts and add them in this section 

'eslintconfig' 
this section in CRA uses CRA configuration for eslint for code quality checks 
( CRA has this eslint preconfigured ! ) 

'browserlist '
This specifies what versions the application supports 
again CRA comes with predeafult configured support for specified browser versions !


note about css :
in new js we can import css files and use them !

note about mocking api calls :
there are a number of options such as 'json server'


note about node / npm :
in npm we create a npm shortcut / command to run desired script 
by convention  we can define a shortcut starting with 'start' and name of the shortcut.
then node will always run the pre script when we ask to execute the script with shortcut 

Notes about JSON server :
this is a great mocking tool 
in addition it will even write the changed data to a json db file 
so we can even simulate real create / update / delete / select behaviour !!! 

any script that you create you can also create a comman
what is 'deep linking' ?

react concepts :
other frameworks 'put js in html'
react and jsx puts 'html in js' - polar opposite of what other frameworks do !

different ways to create react components :
4 ways :
createClass , ES class , Function , Arrow function 

createClass : ( this is no longer popular )
var abc = React.createClass({
		render:function () {
			return(
				<h3>hello world</h3>
			);
		}
	}
});

JS class component : ( this is what we will use for some of the components ) 
class HelloWorld extends React.Component{
	render(){
		return(
			<h3>hellow world</h3>
		);
	}
}

Function component: ( this will be used extensively )
function HelloWorld(props){
	return(
		<h3>hellow world</h3>
	);
}

Arrow functions : ( this is shorter terser syntax , use this or Function component above )
const HelloWorld = () => <h3>hellow world</h3>

NOTE for arrow functions assigned variable should be 'const'

when to use Function Components Vs Class components ?
dont have to use 'this' so less confusion 
less code is required for function components 
NOTE : with React hooks function components can almost do everything that class components do !

so it is preferred to write function components ! as compared to class components 

if you are using react version 16.8 you would need to use class components 
after 16.8 with react hooks you almost dont need class components 

conclusion : as far as possible use function based components 


about modules :
es modules - everything in modules is private by default 
which is why we need to export to make our module available to others 

about CRA :
CRA is configured to look at 'index.js' at root 
so a react app created WITHOUT cra would not be using the index.js at root !

about named imports :
This is an example:
import {render} from "react-dom"; 

this is similar to :
import ReactDOM from "react-dom"; 
const render = ReactDOM.render ;

So in both cases we are creating a variable 'const' that s assigned the function 'ReactDOM.render' !!!

JS basics about assigning functions to variables :
This is a CORE and critical concept to understand 
In JS you can assign functions to variables !
this is a radical concept which we have not encountered while programming in java !
Ex : 
const abc = ReactDOM.render;
here render function is assigned to variable 'abc' 

1. NOTE we can also define a function inside another function !!!
Ex:
function App() {
  function getPage() {
    if (window.location.pathname === "/about") {
      return <AboutPage />;
    } else {
      return <HomePage />;
    }
  }

  return (
    <div className="container-fluid">
      <Header />
      {getPage()}
    </div>
  );
}


about ReactFragment:
when we want to return more than 1 html element we have to wrap them within <div>
so this adds extra <div> unnecessarily.
to avoid this we can use <ReactFragment> which we can use to enclose other html elements 
this avoids adding an unnecessary extra div tag 

note about react router :

**Note about Props:**
they allow us to pass properties to components.
Ex:

`function App(props){
return <p>hello {props.username}</p>
}`
Here the component App expects that it is passed a property by name of 'username'
Now here is an example of passing a value to this component:
`<App username="abc" />`

**useful tools :**
mockapi 
babeljs.io ( website to play with jsx js css etc )  Extremely useful to test out your jsx and js 

NOTE:
props is immutable ( cannot be changed ) 
if we need to change values we should use 'state'
in case of state - we need to use setState

**Notes about render:**
Render is invoked whenever state or props changes.

**Notes about Promise:**
An alternate to Promise is async / await

**Notes about state:**
State is mutable and can change.
Here is an example of how state is changed :
`class App extends React.Component{`
   `state = {`
   `userName: "abc"`
   `};`

   `componentDidMount(){`
     `//call an API and get results back `
     `this.setState({courses: return_value_from_API})`
   `}`
`}`

NOTE - we should set state by using the method 'setState'
NOTE - in above example the state of the earlier attribute is NOT impacted ( userName ) while we set state in componentDidMount 

**Hooks:**
as of react 16.8 almost everything can be done with function based components using Hooks .
So class based components would hardly be required.

There are 10 hooks provided by React out of which 3 are more commonly used:
* useState - handle state
* useEffect - side effects
* useContext - access data in context


***
Hooks :
only work with function based components 

with hooks introduced in react 16.8 we dont need class based components 
with hooks we can almost do everything with function based components 
hooks work with state and props 
since we do not use class based components we do not have to deal with 'this' which is confusing 

3 types of hooks most commpnly used :
useContext 
useState 

Ex of Hook 'useState'

import React , {useState} from "react";

function App(){

	const [email,setEmail] = useState("");
	
	( the above line initiates state called 'email' with a setter function for that state called 'setEmail' )
	( on the RHS the state attribute 'email' is initialised with empty string specified.
	( we could have initialised it with a value this way too : )
	const [email,setEmail] = useState("abc");
	
}

Ex of Hook 'useEffect'
it runs immediately after each render 
it handles side effects when react renders 
in below example useEffect gets called when user clicks the button 
this is like componentDidMount and componentDidUpdate 

import React , {useEffect} from "react";
function App(){
	const[count,setCount] = useState(0);
		
	<button onClick={() => {setCount(count + 1)}}>click me </button>
	
	useEffect(
		() => {
			document.title = "You clicked ${count} times ";
		}
	);
}

Note in above example of 'useEffect' we need to provide a second parameter 
This parameter will specify on what condition should this react hook be invoked 
if we do not specify this hook then the hook could get continuosly invoked.

so :
	useEffect(
		() => {
			document.title = "dude you clicked it ${count} times !!!";
		},<count>
	);

so when we use reactHook's 'useEffect' then this hook can get triggered when :
componentDidMOunt , domponentWillUnmount, and componentDidUpdate  ( life cycle events in class based component ) 


with Hooks you can share logic across components 


Hook rules :
can only be called from function components 
hooks must be declared at the top ( cannot be declared conditionally ) 

note:
all function based components receive props as their default argument 
probably we cannot pass any more arguments to function components 

propTypes are only available in development mode 


what is a 'named import ' ?
Ex:
import { Route } from "react-router-dom";

Here the way we import 'Route' is called 'named import'

advantage of Routing :
complete reloading of app is avoided , no posting back to server anymore 
page reloads is avoided when we use routing 

this is done by using Link rather than <a />

rather than 'Link' use 'NavLink' so that it can be styled 
Link / NavLink should be used instead of <a />



***
place all test files within a folder called __tests__
or
any files named as *.spec.js OR *.test.js will be tested by jest 

jest globals :
it and describe 

they are methods to which we pass a function - and jest will execute that function 


***
#1
Use VSCode

#2
prettier plugin for vscode 
	install plugin 
	after installation >> File >> Preferences >> settings >> search for 'formatOnSave' >> check the checkbox 
	Now whenever you save the extension will format your code .

#3
eslint plugin for VSCODE

#4
on command prompt navigate to desired directory and run the command :
npx create-react-app@3.0.1 ps-flux

This will set up a vanilla template react project.

#5
use npm to install following additional components:
flux ( used for state mgmt ) 
react-router-dom
bootstrap

command:
npm install flux@3.1.3 react-router-dom@5.0.0 bootstrap@4.3.1

#6
delete all files in 'src' folder except index.js 

#7
import css in 'index.css'
webpack will handle this 

#8
set up a mock api ( ) >> we will use json server  
	one of the many advantages is you can set 'timeout' and observe your ui how it behaves
	so we get a lot of control
	
#9
install  json server and a few other packages :
npm install -D cross-env@5.2.0 npm-run-all@4.1.5 json-server@0.15.0

-D will ensure that these packages will be written under dev dependencies when written to package.json 
cross env is a utility to set env variables 
npm run all utility to run scripts 
json-server mocking server 

-------------------------------------------------------------------------------------------------------------
axios is a good mocking library 

we have decided to try 'nock'

install 'nock' locally:
npm install --save-dev nock
--------------------------------------------------------------------------------------------------------------
to mock fetch - we will try : 'fetch-mock'

NOTE : jest tests run in node AND node does NOT have 'fetch'
so we need a library here too 
so we will try : 'isomorphic-fetch'

add them both as dev time dependencies 






***
setting up a development environment :
#1	choosing editor >> use VS code 
#2	import editorconfig plugin to VS Code
#3	create a new workspace in VS Code
#4	add desired folder into workspace ( this is where we will start building our code )
#5	install node and npm 
#6	get sample json package file from gitgub cory house example and save it in project folder root 
	( https://gist.github.com/coryhouse/29bd1029b623beb4c7f79b748dcba844 )
#7	this file contains all of our dependencies required - to install them run the command :
	npm install 

***
npm basics ( start on Oct 07 2019 ) 
----------------------------------------------------------------
npm is a 'package manager' 

'package' is a directory with more than 1 file while 'module' is a single file 

when we work with npm we are actually working with 'packages'

common use of npm is to work with other peopls sample project 
typical workflow is :
git clone <others project >>

once project is cloned - then we need to 'install'

command to install is :
npm install 

this will install any dependencies noted in the 'package.json' of the project you cloned 
( so this seems similar to maven pom file ) 


NOTE:
npm maintains configurations in a file called : .npmrc
location typically is : C:\Users\smarathe

NOTE :
to install dependencies the dependency needs to have its 'package.json' defined in 'package.json'

package.json file :
used to track the dependencies / libraries that your project needs .

how to create package.json file ?
command is :
npm init 

the above is an interactive script 

NOTE:
the installed dependencies could have 'start' defined in 'scripts' section of 
to install 3rd party packages ( dependencies ) :
npm install <<name_of_dependency>>

to install a package / dependency :
npm install <package_name>



if you dont know the name of the dependency to install but you have its github link :
you can still install using the command : ( !!! ) 
npm install <<URL of package >> 

sometimes you need to install a git 'jist' 
( jist are sometimes created when we want to test some stuff before we commit to a branch ) 
npm install gist:hash 

to list installed packages :
npm list --depth 0

sometimes 

***
oct 04 2019:
webpack 

webpack works very well with react 

earlier js did not need builds 

why webpack ?
	#1
	when browser sends request to server - there can be a lot of back and forth communication 
	( browser asks for css, js etc files from server ) 
	
	since we as developers try to work in components ( we create a js file for each component ) there can be 100's of components ( files ) 
	so now when browser needs these files it will request the server 
	as a result a lot of back and forth will occur.
	
	solution >> the browser does not care whether the js code is in 1 file or multiple files 
	so what we do is bundle / combine all js files into a common single file 
	this is what webpack does !!!
	
	#2 size of code 
	most servers will bundle down stuff before sending it over n/w 
	in js there is a lot of whitespace ( which occupies bytes ) 
	using 'minifiers' it reduces empty space and also tries to optimise further by refactoring code to reduce lines of code ) 
	thus size of code is reduced and improves application performance 
	
	#3 browsers only support older versions of js 
	'transpilers' can change the new js code to a version that browsers support 
	so in development we can use features of ECMA script 6 but browsers only support ECMA script 5 
	( ex : default method parameter value is only supported in ecma 6  ) 
	
	#4 linting 
	this is more like checkstyle , pmd ! 
	NOTE : IDE will alsohelp in linting 
	
	so all of these things can be taken care of by using webpack  so building js is now becoming a default step !
	
alternatives to webpack :
	2 types >> server side tools 
	task runners >> grunt and gulp 
	lots of things can be done - has loads of features 
	so you could also use grunt / gulp 

	another tool is browserify.
	
webpack works well with npm ( not bower ) 
webpack needs us to work with 'module system'

different types of module system:
amd , commonjs ,ES6 modules 

working with webpack : commandline 

to install webpack : ( needs node ) 
npm install webpack -g 
( -g flag is to install it globally ) 
I am assuming it is like setting it on PATH in windows ?


	
	
	
	
questions:
what are modules ( module system - which is required for file order ) 

***
some good ui libraries for table pagination:
https://www.npmjs.com/package/react-table
https://mdbootstrap.com/docs/react/tables/pagination/
