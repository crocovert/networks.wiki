
</head>
<body lang="en-US" link="#000080" vlink="#800000" dir="ltr"><h1 class="western">
General process</h1>

<h1 class="western" style="page-break-before: always">Network</h1>
<h2 class="western">Individual transport modes networks (walking,
cycling, car, &hellip;)</h2>
<p>Example with OSM&nbsp;:</p>
<ol>
	<li><p>QuickOsm Plugin&nbsp;: To get OSM data (roads &amp; streets)
	key=&rsquo;highway&rsquo;</p>
	<li><p>&laquo;&nbsp;<b>v.net.clean.advanced</b>&nbsp;&raquo; &nbsp;:
	To transform OSM layer into a planar graph (cut lines at junctions)</p>
	<li><p>&laquo;&nbsp;<b>update field</b>&nbsp;&raquo;&nbsp;: To add
	new fields to the linear layer 
	</p>
	<ol>
		<li><p>direction (type&nbsp;:char[1]  value=&rsquo;1&rsquo;)</p>
		<li><p>length (type double value=$length)</p>
		<li><p>time (type double value=$length*60/4000 for a walking speed
		of 4km/h)</p>
		<li><p>spread (type char[1] value=&rsquo;3&rsquo; if spread allowed
		from both sides of the road (attribute needed for isochrone with
		&lsquo;linear interpolation&rsquo; algorithm)</p>
		<li><p>passable (type char[1] value=&rsquo;0&rsquo; if every line
		element is passable (attribute needed for isochrone with &lsquo;linear
		interpolation&rsquo; algorithm)<br/>
<br/>
If you are building a
		walking network for example, you have to set motorways as
		impassable with no spread allowed (&rarr; direction=&rsquo;0&rsquo;
		, spread=&rsquo;0&rsquo; and passable=&rsquo;3&rsquo;)</p>
	</ol>
	<li><p>&laquo;&nbsp;<b>reverse _arcs</b>&nbsp;&raquo;In general,
	it&rsquo;s better to have an oriented graph (easier to manage with
	results on links which are oriented). You have to reverse arcs and
	add them in the linear layer</p>
	<li><p>&laquo;&nbsp;<b>build_graph</b>&nbsp;&raquo;. You have to
	build a graph with and start node id and end node id from each arc
	and generate a nodes layer.</p>
	<li><p>&laquo;&nbsp;<b>Musliw individual network</b>&nbsp;&raquo;.
	Your have to create a musliw individual network component. You can
	have serveral individual networks (walking, cycling , car). Each
	component could have specific direction and travel time (ex&nbsp;:
	walk_direction, cyclcing_direction, walking_time, cycling 
	attributes). When your create the musliw network component you can
	add a prefix before the node ids to differenciate modes (w for
	walking, b for bike,&hellip;)</p>
	<li><p>&laquo;&nbsp;<b>Isolated nodes</b>&nbsp;&raquo;. If you want
	to keep only nodes that are connected to the main network you can
	use this algorithm which will not keep isolated nodes. It prevents
	to select non connected node later for routing algorithm</p>
</ol>
<h2 class="western">Timetable based modes networks (PT, flights,
ferries, trains, &hellip;)</h2>
<p>Timetable based modes are made from GTFS files&nbsp;:</p>
<ol>
	<li><p>&laquo;&nbsp;<b>Prepare GTFS</b>&nbsp;&raquo;&nbsp;: The
	script build a GTFS with adding in particular an network id (prefix)
	to differenciate stop_id, route_id&nbsp;; trip_id,&hellip; from one
	network to another. The script can also manipulate stop_id string to
	extract your own ID (ex UIC code for rail stations). You can enter
	in this field any function combination you can apply on a Python
	string</p>
	<li><p>&laquo;&nbsp;<b>GTFS import</b>&nbsp;&raquo;&nbsp;: The tool
	import a GTFS (made with prepare GTFS) and generates 3 layers</p>
	<ol>
		<li><p>The stops layer (with ID, name and number to PT stops during
		the calendar and the time period chosen)</p>
		<li><p>The lines layer (with correspond for each line to a
		succession of 2 consecutive stops)</p>
		<li><p>The arc layer (the same a line layer, but without the line
		Id information (&rarr; no multiple arcs). This layer is used only
		to visualise total flows on arcs<br/>
<br/>
At the moment the
		algorithm doesn&rsquo;t deal with shapes.txt as shapes.txt are
		defined for trips and not for segments (two consecutive stops)</p>
	</ol>
	<li><p>&laquo;&nbsp;<b>Musliw_timetable_network</b>&nbsp;&raquo;.
	This algorithm works from a GTFS file (made with prepare GTFS) and
	generates a Musliw time table component. Your have to choose a
	calendar period which is included in the GTFS calendar. You could
	several timetable networks components</p>
</ol>
<h2 class="western">Connectors</h2>
<p>To allow intermodality, you have to generate connectors.</p>
<p>Connectors are virtual arcs from two Musliw network components
(generally PT stops and roads nodes), but it can also be links
between bike sharing stations to walking nodes or/and bike nodes to
simulate the combination walking/bike share.</p>
<p><br/>
<br/>

</p>
<ol>
	<li><p>&laquo;&nbsp;<b>Build connectors</b>&nbsp;&raquo; generates
	arcs from a stops layer to a nodes layer (roads). It generates a
	Qagis layer and in the same time the corresponding Musliw network
	component (same name but with a txt extension). 
	</p>
</ol>
<p>You must take care of the mode id when generating connectors as it
will enable you to disable or customize weights factors according to
these ids.</p>
<h2 class="western">Multi-modal transport network</h2>
<p>You have to select every Musliw network component you need to
build your own multimodal network (individual modes components,
timetable based modes components, connectors components)</p>
<ol>
	<li><p>&ldquo;<b>concatenate networks</b>&rdquo;.  Choose the
	components your need. They will be added in one network file (global
	network). You can copy the components into a specific folder to help
	you selecting the right components</p>
</ol>
<p><br/>
<br/>

</p>
<p>NB: If you want to specify custom turning movements or transfers,
you need to edit the file manually as it doesn&rsquo;t exist an
algorithm for this at the moment.</p>
<h1 class="western">Matrix</h1>
<p>You need to generate a Musliw matrix file to specify the routing
computation command you need.</p>
<p>A matrix containes information about the origin-destination nodes,
the day and the desired departure or arrival time and the number of
passengers for assignment.</p>
<p><br/>
<br/>

</p>
<p>3 algorithms are currently available. You have to choose the most
relevant</p>
<ul>
	<li><p>&ldquo;<b>musliw simple matrix</b>&rdquo;: This script
	generate a one od matrix by clicking the origin and destination
	points on a map. It can add the od to an existing matrxi file</p>
	<li><p>&ldquo;<b>musliw matrix simple list</b>&rdquo;: this script
	generates a square matrix (or diagonal) from a set of points</p>
	<li><p>&ldquo;<b>musliw matrix double liste</b>&rdquo;: this script
	generates a rectangle matrix from two sets of points</p>
</ul>
<p><br/>
<br/>

</p>
<h1 class="western">Parameters</h1>
<ul>
	<li><p>&ldquo;<b>Musliw parameters</b>&rdquo;: This algorithm
	generated a set of Musliw routing parameters. You must specify
	different weights, select different links types, customize output
	files and shortest paths algorithm parameters.</p>
</ul>
<p><br/>
<br/>

</p>
<h1 class="western">Multimodal routing computation</h1>
<p><br/>
<br/>

</p>
<p>&ldquo;<b>Musliw computation</b>&rdquo;: This script is the core
of the multimodal routing. It calls a .NET exe file &ldquo;Muslic.exe&rdquo;
with the following arguments:</p>
<ul>
	<li><p>Musliw network file</p>
	<li><p>Musliw matrix file</p>
	<li><p>Generic output file name</p>
	<li><p>Musliw parameters file</p>
	<li><p>Musliw turning movements of transfers (optional)</p>
</ul>
<p><br/>
<br/>

</p>
<p>The algorithm works also on Linux, but you have to install the
Mono runtime previously. 
</p>
<p>Several output files are produced depending of which were
selected.</p>
<h1 class="western" style="page-break-before: always">Result analysis</h1>
<h2 class="western">Accessibily map from links</h2>
<p>If you want to produce an accessibility map based on , here is a
process using the &ldquo;networks&rdquo; provider.</p>
<ol>
	<li><p>In musliw parameters, you should have selected &ldquo;without
	timetable links&rdquo; in the &ldquo;output links times?&rdquo; form</p>
	<li><p>&ldquo;<b>Update ti tj</b>&rdquo;: This script will scan the
	&lt;FILENAME&gt;_temps.txt and will create ( if they are not
	existing) or update fields (I often call &ldquo;ti&rdquo; and &ldquo;tj&rdquo;
	for time at node I, time at node j) form the links layer with the
	corresponding value in output file corresponding to cumulative
	travel times (or any other musliw output file field) at start node
	and end node.</p>
	<li><p>&ldquo;<b>Linear interpolation</b>&rdquo;: This script will
	generate a grid by performing and deterministic line-based
	interpolation (
	<a href="http://geomatica.como.polimi.it/workbooks/n12/FOSS4G-eu15_submission_35.pdf">http://geomatica.como.polimi.it/workbooks/n12/FOSS4G-eu15_submission_35.pdf</a>
	).</p>
	<li><p>&ldquo;<b>Isovalue polygons</b>&rdquo; generates isovalue
	polygons from the grid previously generated. Isovalue polygons
	enable indicators socioeconomic indicators based on multimodal
	accessibiliy</p>
</ol>
<h2 class="western">Accessibily map from nodes</h2>
<p>You can also wants to produce an accessibility map based on nodes
results. The map will be less precise, but you can others
interpolation algorithms</p>
<ol>
	<li><p>In musliw parameters check &ldquo;output nodes times&rdquo;</p>
	<li><p>Open in qgis the &lt;FILENAME&gt;_noeuds.txt (text file with
	&ldquo;;&rdquo; as delimiter)</p>
	<li><p>Perform a join base on node ID with the nodes layer 
	</p>
	<li><p>Perform an interpolation algorithm (IDW, Delaunay, &hellip;.)</p>
	<li><p>You can generate isovalue polygons with &ldquo;<b>Isovalue
	polygons</b>&rdquo;</p>
</ol>
<h2 class="western">Other analysis</h2>
<p>Other types of analysis are available on github
<a href="https://github.com/crocovert/scripts_qgis">https://github.com/crocovert/scripts_qgis</a>
. These scripts are only in french and for Qgis 2.</p>
<p>They will be upgraded for Qgis 3 soon.</p>
<p><br/>
<br/>

</p>
<ul>
	<li><p>calcul_socioeco.py: perform for example the sum of
	inhabitants in the isovalue polygons</p>
	<li><p>autoconnectors.py: generates connectors between nodes of the
	same layer in a certain radius</p>
	<li><p>decalage_lignes: generates attributes your can use to shift
	flows to produce a flow map with superposed links (PT map style, or
	traffic map (truck and car in different colors)</p>
	<li><p>fichier_aff.py: fill an attribute in the link layer with the
	total volume on links or on lines</p>
	<li><p>fichier_od.py: compute indicators for each od, when you have
	for have produced several calculation per od (ex: every 15 minutes
	during 2 hours)</p>
	<li><p>fichier_temps: the same as fichier_od.py but for each link
	instead of each od</p>
	<li><p>itineraires.py: computes paths (need a &lt;filename&gt;_temps.txt
	) and the link layer by selecting links and generates a routes layer
		</p>
	<li><p>arborescence.py: select one or several links. This will
	produces a flow map from all passengers who are using these links.
	(to know for example the routes used by people circulating on a
	bridge  or entering into a specific station)</p>
	<li><p>trafic.py: Create flow map objects (polygons) with a nice cut
	consecutive lines.</p>
</ul>
</body>
</html>
