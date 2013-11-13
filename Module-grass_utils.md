<h2><a name="types">Data Types</a></h2>

<h3 class="typedecl"><a name="type-error">error()</a></h3>
<p><tt>error() = term() | {eleveldb, binary()}</tt></p>


<h3 class="typedecl"><a name="type-graph">graph()</a></h3>
<p><tt>graph() = atom() | pid()</tt></p>


<h3 class="typedecl"><a name="type-path">path()</a></h3>
<p><tt>path() = [<a href="#type-vertex">vertex()</a>, ...] | []</tt></p>


<h3 class="typedecl"><a name="type-vertex">vertex()</a></h3>
<p><tt>vertex() = binary()</tt></p>


<h2><a name="index">Function Index</a></h2>
<table width="100%" border="1" cellspacing="0" cellpadding="2" summary="function index"><tr><td valign="top"><a href="#find_path-3">find_path/3</a></td><td>Find path between verticies 'From' and 'To' in the graph G.</td></tr>
<tr><td valign="top"><a href="#find_short_path-3">find_short_path/3</a></td><td>Find shortest path between verticies 'From' and 'To' in the graph G.</td></tr>
</table>

<h2><a name="functions">Function Details</a></h2>

<h3 class="function"><a name="find_path-3">find_path/3</a></h3>
<div class="spec">
<p><tt>find_path(G::<a href="#type-graph">graph()</a>, From::<a href="#type-vertex">vertex()</a>, To::<a href="#type-vertex">vertex()</a>) -&gt; <a href="#type-path">path()</a> | {error, <a href="#type-error">error()</a>}</tt><br></p>
</div><p>Find path between verticies 'From' and 'To' in the graph G.
   Implementation of depth-first search algorithm.</p>

<h3 class="function"><a name="find_short_path-3">find_short_path/3</a></h3>
<div class="spec">
<p><tt>find_short_path(G::<a href="#type-graph">graph()</a>, From::<a href="#type-vertex">vertex()</a>, To::<a href="#type-vertex">vertex()</a>) -&gt; <a href="#type-path">path()</a> | {error, <a href="#type-error">error()</a>}</tt><br></p>
</div><p>Find shortest path between verticies 'From' and 'To' in the graph G.
   Implementation of breadth-first search algorithm.</p>
