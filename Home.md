## Welcome to the Ng-TimeMap rc 1 wiki!




###Setup
All ng-TimeMap instances require Bootstrap, [VivJS](http://visjs.org), jQuery and OpenLayers3  you can obtain the latest versions of these libraries at the above links. Ng-TimeMap can be used as _client-side library_ for rendering timemaps or as a discrete _nodejs web app_ for _creating, editing and rendering timemaps_. Those wishing to use the client side library should include above libraries in the **head** of their HTML document and the following ng-timemap files in the **body**.
A full installation of the client-library will include the following files.
>    <!-- Begin JS includes for ng-TimeMap -->
>     <script src="/plugins/js/jquery.multi-select.js"></script>
>     <script src="/js/classes/gDriveLoader.js"></script>
>     <script src="/js/lib/overloads.js"></script>
>     <script src="/js/classes/ui.js"></script>
>     <script src="/js/classes/marker.js"></script>
>     <script src="/js/classes/geojsonlayer.js"></script>
>     <script src="/js/classes/makerset.js"></script>
>     <script src="/js/classes/remotelayer.js"></script>
>     <script src="/js/classes/timeline.js"></script>
>     <script src="/js/classes/map.js"></script>
>     <script src="/js/timemap.js"></script>
>     <!-- End JS includes for ng-TimeMap  -->

At minimum, you need the following:

>    <script src="/plugins/js/jquery.multi-select.js" type="text/javascript"></script>
>     <script src="/js/lib/overloads.js"></script>
>     <script src="/js/classes/ui.js"></script>
>     <script src="/js/classes/marker.js"></script>
>     <script src="/js/classes/makerset.js"></script>
>     <script src="/js/classes/timeline.js"></script>
>     <script src="/js/classes/map.js"></script>
>     <script src="/js/timemap.js"></script>

TODO: Create minimized version of base library

To initalize the timemap itself, place the following code into the _body_. Fill in the CAPITALIZED sections as desired
> 	<script type="text/javascript">
> 	var app = {}; //Application Namespace
> 	app.INSERT_NAME_HERE = new timemap(app,{
> 	'map':'SOME DIV ID', // render location for openlayers map
> 	'timeline':'SOME DIV ID', // render location for visjs timeline
> 	'data': SOME JS ARRAY, // array of valid map items (see below for constructors)	
> 	'key': "SOME GOOGLE DRIVE SPREADSHEET KEY", // Key of google drive publicly accessible spreadsheet 
> 	'debug': false //render error messages?
> 	});
> 	</script>