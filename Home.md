Welcome to the Plotarithmic wiki!

Plotarithmic is a very specific jQuery based graphing library.  While there exist many great graphing libraries such as [Flot](http://www.flotcharts.org/), they have all sacrificed speed for general use.  In my application, speed was a paramount necessity, so I have done the reverse.  This graphing tool has very limited options and scope but is very fast.

I designed it to be as simple as possible, with an interface similar to Flot to make for an easy understanding and transition.  Here is as an example setup I created to demonstrate a graph:

`<script type="text/javascript" src="BackgroundDrawer.js"></script>
<script type="text/javascript" src="DataFormatter.js"></script>
<script type="text/javascript" src="EventsHandler.js"></script>
<script type="text/javascript" src="MainPlotter.js"></script>
<script type="text/javascript" src="Plotarithmic.js"></script>
<script type="text/javascript" src="HelperFunctions.js"></script>
<script type="text/javascript" src="jquery-1.11.2.min.js"></script>
<script type="text/javascript" src="main.js"></script>

<html>
<head>
<title>Plotarithmic Example</title>
</head>
<body style="background: gray;">
<div>
 <div id="GraphExample" style="height: 300px; width: 600px;"></div>
</div>

<div>
 <div id="GraphExample2" style="height: 300px; width: 600px;"></div>
</div>
</body>
</html>
`