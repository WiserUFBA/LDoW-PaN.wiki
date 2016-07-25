<h1>RDFaLiveExtension tool: a Tutorial for presentation and navigation.</h1>

<p>The main goal of the RDFaLiveExtension tool is to support friendly PRESENTATION and NAVIGATION over RDF (Linked Data) embedded in HMTL pages.</p>

<p>The RDFaLiveExtension was initially tested for DBPedia pages, but it can be used on any other RDFa pages. This tutorial will present: (A) installation instructions for the RDFaLiveExtension; (B) basic instructions for tool usage (presentation); (C) and, instructions for how to navigation with a DBPedia Linked Data resource over the Web.</p>

<h2>(A) Installation instructions</h2>

<p> There is just one pre requisite for the RDFaLiveExtension usage: the <b> <a href="https://www.google.com/chrome/" target="_blank">Google Chrome browser</a> </b>. </p>

<p> Since the RDFaLiveExtension was developed as a Chrome plugin, its installation is quite simple.  You just should to execute the following steps: </p>


<ol>
	<li>Download the plugin (RDFaLiveExtension.crx file): <a href="http://homes.dcc.ufba.br/~prazeres/rdfalive/RDFaLiveExtension.crx">plugin</a></li>
	<li>Open the Google Chrome browser.</li>
	<li>Click on the icon <img src="http://homes.dcc.ufba.br/~prazeres/rdfalive/config.png" alt="Canto superior direito"/> on the top right of the Google Chrome browser.</li>
	<li>Click on <b>Settings</b>.</li>
	<li>Click on <b>Extensions</b> on the top left of the Google Chrome browser.</li>
	<li>In your computer, open the folder where you saved the plugin (RDFaLiveExtension.crx file).</li>
	<li>Drag the RDFaLiveExtension.crx file and drop it in Chrome extension page.</li>
	<li>When you finish to drop the file, click on Add and it should show a message informing the plugin was successfully installed.</li>
	<li>Then, RDFaLiveExtension is ready to be used. Below is explained how to use the tool.</li>
</ol>



<h2>(B) Instructions for utilization (PRESENTATION)</h2>

<p>The following instructions use the Linked Data resource "Brazil" from DBPedia to show how one PRESENT a Linked Data resource in RDFaLiveExtension.</p>

<ol>
	<li>Click on the following link to open the resource: <a href="http://dbpedia.org/page/Brazil" target="_blank">Brasil</a></li>
	<li>Notice that a resource in DBPedia has the following standard presentation of its Linked Data information: </li>
	<br/>
	<img src="http://homes.dcc.ufba.br/~prazeres/rdfalive/resource.png" alt="Brasil"/>
	<br/><br/>
	<li>On the "Brazil" resource page, click on the Google Chrome <img src="http://homes.dcc.ufba.br/~prazeres/rdfalive/rdfIcon.png" alt="Ícone RDF"/> icon in the upper right corner of the browser.</li>
	<li>A new browser tab will open, wait for the entire page to load in the new tab. Notice that this new page will look like this:</li>
	<br/>
	<img src="http://homes.dcc.ufba.br/~prazeres/rdfalive/rdfa.png" alt="Brasil"/>
	<br/><br/>
	<li>Now, RDFaLiveExtension presents the DBPedia resource in a friendly way.</li>
	<li>Notice that the Web page can be divided into 11 parts, as illustrated in the figure above. This numbering is used hereinafter to describe the navigation with the use of the tool.</li>
</ol>

<h2>(C) Instruction for NAVIGATION over the Linked Data resource "Brasil"</h2>

<p>The following instructions use the Linked Data resource "Brazil" from DBPedia to show how NAVIGATE in a Linked Data resource by using RDFaLiveExtension.</p>


<ul>
	<li>When browsing the "Brazil" resource, information can be presented in two ways: internal pages; or new browser tabs. In general, information that is directly related to the current resource is presented in internal pages. And the information that is indirectly related is presented in new browser tabs.</li>
	<li>Parts 1 and 6 are static information about the resource ("Brazil") and without any kind of navigation.</li>
	<li>Parts 2, 3, 4, 10 and 11 are traditional web links to further information about "Brazil". The user can: see images about "Brazil" (part 4); access Web sites related "Brazil" (parts 2 and 3); and access other resources related to "Brazil".</li>
	<li>Part 8 presents news story related to "Brazil". The user can: navigate over various news; click on a news story and see it in detail in a new browser tab.</li>
	<li>Parts 7 and 9 are the two most interactive forms of navigation in the resource being presented.</li>
	<li>Part 7 presents all the properties (grouped by facets) of the resource being presented. In Part 7 navigation is performed through tooltips that appear when the user moves the mouse over the <img src="http://homes.dcc.ufba.br/~prazeres/rdfalive/icon_unknows.png" alt="Ícone ?"/> icon. In these tooltips the user can click the <img src="http://homes.dcc.ufba.br/~prazeres/rdfalive/icon_plus.png" alt="Ícone +"/> icon to get more information about the chosen property.</li>
	<li>It is noteworthy that the tooltip displayed in Part 7 only shows information about a property of the chosen facet. For example, the facet "Leader (5)" indicates that "Brazil" has 5 "Leader" properties. Thus, if the user wants to display all those 5 properties, it can use the "Drag and Drop" (see part 9).</li>
	<li>To use the "Drag and Drop" (part 9) the user clicks (hold the click) on the facet (in Part 7), for example in "Leader (5)" and drag it to the part 9 (a text field). Thus, all the 5 properties of the facet "Leader (5)" will be displayed.</li>
</ul>