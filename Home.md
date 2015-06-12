# Web App Frameworks

There are many web app frameworks out there. They differ in how *opinionated* and *holistic* they are. The more opinionated and holistic, the more likely they are to call themselves "frameworks"; otherwise, they usually call themselves "libraries". The most popular ones are:

* Opinionated (= the framework forces you to do things in a certain way, usually the best practice way, with the benefit of **developer productivity** and **facilitated team collaboration**):
	* Angular: full framework
	* Ember: full framework
* Less opinionated:
	* Backbone: lightweight
	* React: mostly about the V in MVC

# Philosophy of Web Apps

* Components of a web page:
	* HTML <-> Page layout, hierarchy of HTML elements
	* CSS <-> Styling of HTML elements
	* Javascript <-> Animation of HTML elements (make them appear, disappear, change form, move around, etc.)
* In traditional websites, whenever the URL changes, a long-distance call to a server is triggered to fetch a new page of content. Most of the functionality (whatever coding is needed to render the appropriate content) happens on the server and the server sends back a page. Javascript is merely sprinkled on top of the HTML that the server spits out. In other words:
	* **Web apps: thick client, thin server**
		* Back-end is usually a "RESTful API", i.e. just a supplier of *data*
		* More of the logic and computations and data manipulation will happen on the client, including HTML manipulation
	* **Websites: thin client, thick server**
		* Back-end fetches data, manipulates it and generates the almost-finished HTML
		* Much more than just an API

# REST API

* A REST API is a way for a data source to interface with other programs that need to consume the data it is storing
* It receives requests for data and sends it back, both over the HTTP protocol.
* Four main types of requests under the HTTP protocol:
	* GET <-> reading data
	* POST <-> creating data
	* PUT <-> updating data
	* DELETE <-> deleting data
* A REST API is a *series of structured URL endpoints* that receive HTTP requests and send back structured *data*, *not* HTML pages. Usually the data is formatted in **JSON format**. Another common format is XML.
* This data is then consumed by the application to turn it into actual UI content.

# DOM

Document Object Model. It's the tree representation of HTML page content. Objects in the DOM tree may be addressed and manipulated by using methods on the objects.

# MVC

* Model
	* Fetches the data
	* Manages the data (updates it if necessary)
* View
	* Captures DOM events
	* Coupled with templates to generate output on the page
* Controller
	* Adapts/prepares the data for the views
	* Can send commands to model to update its data
* Components:
	* Upcoming and about to gobble up all of the above into a single unit. Cf. "routeable components" soon to come in Ember

# Chrome Dev Tools

* Ember Inspector

# Ember Key Concepts

* Router, deep linking and URL
	* What characterizes the web is the URL and the fact that app state can be *serialized* into a URL and that apps can *deep link* into each other. *Totally impossible in native apps*. This is **cool**.
	* `http://example.com/posts/11/comments?sort=desc&author=john`

* Ember CLI folder structure
	* Gets eventually "compiled" into a good old single Javascript file to be attached to the HTML through the good old `<script>` tag.
	* Structure is MVC-driven
	* **Modularity**: this is a taste of the future Javascript brought to us in advance by the designers of Ember CLI. This import/export of modules is not technically possible in Javascript today but will be in the future.

* Template engine **Handlebars**
	* Super-intuitive, well-designed
	* Template-driven development ("death to selector-based programming")
	* Basically like HTML on steroids. Insert "moustaches" in your HTML to make it dynamic.
	* Two-way binding (now by default, not so in the future)
	
* **Computed properties**
	* Properties of Ember objects that depend on the value of *other* properties and whose value will get updated everytime the value of the dependent properties change
	* This is a crucial concept in all web app frameworks. Highly changes your programming style. Makes it much more declarative.

# D3.js

* Trivia
	* Celebrated data visualization library
	* Creator considered a superman
	* Worked at the NYT for a long-time (all these nice, fancy and super-useful visualizations that you have seen from the NYT are in great part his doing)
* Principles
	* A library that *binds* DOM elements to data
	* Manages transitions of charts when underlying data is updated
		* Great variety of interpolators
			* Numbers
			* Arrays
			* Objects
			* Colors
			* Coordinates
		* Easing functions
	* Scales:
		* Quantitative scales
		* Ordinal scales
	* Behaviors
		* Drag
		* Zoom
	* Algorithms / data layouts: *puts your data in the right shape and computes new attributes for each data point*
		* Force-directed layout
		* Histogram (binning algorithm)
		* Pie
		* Treemap
* Using d3 with Ember:
	* Encapsulate your chart in an Ember component
	* Use computed properties for
		* Data layouts
		* Scales
		* Behaviors
	* Use didInsertElement for attaching behaviors to elements
	* Use a draw function for data joins and transitions and have that function *observe* changes in the underlying data

# Liquid Fire and Physical Design Principles

* Human brain is wired to think spatially and rythmically
* There is a hidden tax on the brain when it interacts with a non-realistic user interface:
	* Things suddenly appearing out of nowhere and disappearing instantly
	* Things moving around or just changing their appearance instantly
* The use of linear interpolation, natural forces and consistent spatial ordering, just makes it easier on the brain and makes the user experience more pleasant, engaging and intuitive
* In Ember, Liquid Fire is the library that enables you to add that "physicality" to your app in a very easy way
