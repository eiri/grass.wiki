<h2><a name="types">Data Types</a></h2>

<h3 class="typedecl"><a name="type-error">error()</a></h3>
<p><tt>error() = not_found | already_exists | {eleveldb, binary()}</tt></p>


<h3 class="typedecl"><a name="type-graph">graph()</a></h3>
<p><tt>graph() = binary() | pid()</tt></p>


<h3 class="typedecl"><a name="type-key">key()</a></h3>
<p><tt>key() = binary()</tt></p>


<h3 class="typedecl"><a name="type-tag">tag()</a></h3>
<p><tt>tag() = {<a href="#type-key">key()</a>, <a href="#type-value">value()</a>}</tt></p>


<h3 class="typedecl"><a name="type-value">value()</a></h3>
<p><tt>value() = term()</tt></p>


<h3 class="typedecl"><a name="type-vertex">vertex()</a></h3>
<p><tt>vertex() = binary()</tt></p>


<h2><a name="index">Function Index</a></h2>
<table width="100%" border="1" cellspacing="0" cellpadding="2" summary="function index"><tr><td valign="top"><a href="#add_edge-3">add_edge/3</a></td><td>Adds edge between verticies 'From' and 'To' in graph G.</td></tr>
<tr><td valign="top"><a href="#add_tag-4">add_tag/4</a></td><td>Adds the attribute to a vertex V in graph G.</td></tr>
<tr><td valign="top"><a href="#add_vertex-2">add_vertex/2</a></td><td>Creates a new vertex V in graph G.</td></tr>
<tr><td valign="top"><a href="#clone_vertex-3">clone_vertex/3</a></td><td>Creates an exact copy of the vertex V1 with name V2 in graph G.</td></tr>
<tr><td valign="top"><a href="#create-1">create/1</a></td><td>Creates a new graph G.</td></tr>
<tr><td valign="top"><a href="#del_edge-3">del_edge/3</a></td><td>Deletes the edge between the verticies 'From' and 'To' in graph G.</td></tr>
<tr><td valign="top"><a href="#del_tag-3">del_tag/3</a></td><td>Removes the attribute with key K from vertex V in graph G.</td></tr>
<tr><td valign="top"><a href="#del_vertex-2">del_vertex/2</a></td><td>Deletes the vertex V in graph G.</td></tr>
<tr><td valign="top"><a href="#destroy-1">destroy/1</a></td><td>Deletes the graph G.</td></tr>
<tr><td valign="top"><a href="#drop-1">drop/1</a></td><td>Deletes all the verticies and edges in the graph G.</td></tr>
<tr><td valign="top"><a href="#edge_exists-3">edge_exists/3</a></td><td>Checks if an edge between verticies 'From' and 'To' exists in graph G.</td></tr>
<tr><td valign="top"><a href="#edges-1">edges/1</a></td><td>Returns a list of all edges of the graph G.</td></tr>
<tr><td valign="top"><a href="#edges-2">edges/2</a></td><td>Returns a list of the edges connecting to the vertex V in graph G.</td></tr>
<tr><td valign="top"><a href="#example-1">example/1</a></td><td></td></tr>
<tr><td valign="top"><a href="#graphs-0">graphs/0</a></td><td>Shows list of available graphs.</td></tr>
<tr><td valign="top"><a href="#init-1">init/1</a></td><td></td></tr>
<tr><td valign="top"><a href="#is_empty-1">is_empty/1</a></td><td>Checks if the graph G have any verticies.</td></tr>
<tr><td valign="top"><a href="#modify_vertex-3">modify_vertex/3</a></td><td>Convinience funtion.</td></tr>
<tr><td valign="top"><a href="#start-0">start/0</a></td><td></td></tr>
<tr><td valign="top"><a href="#start-2">start/2</a></td><td></td></tr>
<tr><td valign="top"><a href="#stats-1">stats/1</a></td><td></td></tr>
<tr><td valign="top"><a href="#stop-0">stop/0</a></td><td></td></tr>
<tr><td valign="top"><a href="#stop-1">stop/1</a></td><td></td></tr>
<tr><td valign="top"><a href="#tags-2">tags/2</a></td><td>Gets all the attributes that belong to a given vertex V in graph G.</td></tr>
<tr><td valign="top"><a href="#tags-3">tags/3</a></td><td>Gets the value of the attribute K in vertex V of graph G
   Return undefined if there is no such attribute.</td></tr>
<tr><td valign="top"><a href="#vertex_exists-2">vertex_exists/2</a></td><td>Checks is the vertex V exists in graph G.</td></tr>
<tr><td valign="top"><a href="#verticies-1">verticies/1</a></td><td>Returns a list of all verticies of the graph G.</td></tr>
<tr><td valign="top"><a href="#verticies-2">verticies/2</a></td><td>Returns a list of the verticies of graph G connected to the vertex V.</td></tr>
</table>

<h2><a name="functions">Function Details</a></h2>

<h3 class="function"><a name="add_edge-3">add_edge/3</a></h3>
<div class="spec">
<p><tt>add_edge(G::<a href="#type-graph">graph()</a>, From::<a href="#type-vertex">vertex()</a>, To::<a href="#type-vertex">vertex()</a>) -&gt; ok | {error, <a href="#type-error">error()</a>}</tt><br></p>
</div><p>Adds edge between verticies 'From' and 'To' in graph G.
   Returns 'ok' even if the edge already exists.</p>

<h3 class="function"><a name="add_tag-4">add_tag/4</a></h3>
<div class="spec">
<p><tt>add_tag(G::<a href="#type-graph">graph()</a>, V::<a href="#type-vertex">vertex()</a>, Key::<a href="#type-key">key()</a>, Val::<a href="#type-value">value()</a>) -&gt; ok | {error, <a href="#type-error">error()</a>}</tt><br></p>
</div><p>Adds the attribute to a vertex V in graph G.
   If the attribute already exists, updates it.</p>

<h3 class="function"><a name="add_vertex-2">add_vertex/2</a></h3>
<div class="spec">
<p><tt>add_vertex(G::<a href="#type-graph">graph()</a>, V::<a href="#type-vertex">vertex()</a>) -&gt; ok | {error, <a href="#type-error">error()</a>}</tt><br></p>
</div><p>Creates a new vertex V in graph G</p>

<h3 class="function"><a name="clone_vertex-3">clone_vertex/3</a></h3>
<div class="spec">
<p><tt>clone_vertex(G::<a href="#type-graph">graph()</a>, From::<a href="#type-vertex">vertex()</a>, To::<a href="#type-vertex">vertex()</a>) -&gt; ok | {error, <a href="#type-error">error()</a>}</tt><br></p>
</div><p>Creates an exact copy of the vertex V1 with name V2 in graph G.
   Duplicates all the edges connecting to V1.</p>

<h3 class="function"><a name="create-1">create/1</a></h3>
<div class="spec">
<p><tt>create(G::<a href="#type-graph">graph()</a>) -&gt; ok | <a href="#type-error">error()</a></tt><br></p>
</div><p>Creates a new graph G.</p>

<h3 class="function"><a name="del_edge-3">del_edge/3</a></h3>
<div class="spec">
<p><tt>del_edge(G::<a href="#type-graph">graph()</a>, From::<a href="#type-vertex">vertex()</a>, To::<a href="#type-vertex">vertex()</a>) -&gt; ok | {error, <a href="#type-error">error()</a>}</tt><br></p>
</div><p>Deletes the edge between the verticies 'From' and 'To' in graph G.
   Returns 'ok' even if the edge doesn't exist.</p>

<h3 class="function"><a name="del_tag-3">del_tag/3</a></h3>
<div class="spec">
<p><tt>del_tag(G::<a href="#type-graph">graph()</a>, V::<a href="#type-vertex">vertex()</a>, Key::<a href="#type-key">key()</a>) -&gt; ok | {error, <a href="#type-error">error()</a>}</tt><br></p>
</div><p>Removes the attribute with key K from vertex V in graph G.
   If the attribute doesn't exists just returns ok.</p>

<h3 class="function"><a name="del_vertex-2">del_vertex/2</a></h3>
<div class="spec">
<p><tt>del_vertex(G::<a href="#type-graph">graph()</a>, V::<a href="#type-vertex">vertex()</a>) -&gt; ok | {error, <a href="#type-error">error()</a>}</tt><br></p>
</div><p>Deletes the vertex V in graph G.</p>

<h3 class="function"><a name="destroy-1">destroy/1</a></h3>
<div class="spec">
<p><tt>destroy(G::<a href="#type-graph">graph()</a>) -&gt; ok | <a href="#type-error">error()</a></tt><br></p>
</div><p>Deletes the graph G.
   This function not only drops all the verticies on the graph, but also
   removes graph's directory and shutting down graph's server.</p>

<h3 class="function"><a name="drop-1">drop/1</a></h3>
<div class="spec">
<p><tt>drop(G::<a href="#type-graph">graph()</a>) -&gt; ok | {error, <a href="#type-error">error()</a>}</tt><br></p>
</div><p>Deletes all the verticies and edges in the graph G.
    Kind of like ab analog of 'drop table' in RDBMS.</p>

<h3 class="function"><a name="edge_exists-3">edge_exists/3</a></h3>
<div class="spec">
<p><tt>edge_exists(G::<a href="#type-graph">graph()</a>, From::<a href="#type-vertex">vertex()</a>, To::<a href="#type-vertex">vertex()</a>) -&gt; boolean()</tt><br></p>
</div><p>Checks if an edge between verticies 'From' and 'To' exists in graph G.</p>

<h3 class="function"><a name="edges-1">edges/1</a></h3>
<div class="spec">
<p><tt>edges(G::<a href="#type-graph">graph()</a>) -&gt; list()</tt><br></p>
</div><p>Returns a list of all edges of the graph G.
   If the graph is empty, returns an empty list.</p>

<h3 class="function"><a name="edges-2">edges/2</a></h3>
<div class="spec">
<p><tt>edges(G::<a href="#type-graph">graph()</a>, V::<a href="#type-vertex">vertex()</a>) -&gt; list() | {error, <a href="#type-error">error()</a>}</tt><br></p>
</div><p>Returns a list of the edges connecting to the vertex V in graph G.</p>

<h3 class="function"><a name="example-1">example/1</a></h3>
<div class="spec">
<p><tt>example(X1) -&gt; any()</tt></p>
</div>

<h3 class="function"><a name="graphs-0">graphs/0</a></h3>
<div class="spec">
<p><tt>graphs() -&gt; [<a href="#type-graph">graph()</a>, ...] | []</tt><br></p>
</div><p>Shows list of available graphs.</p>

<h3 class="function"><a name="init-1">init/1</a></h3>
<div class="spec">
<p><tt>init(X1) -&gt; any()</tt></p>
</div>

<h3 class="function"><a name="is_empty-1">is_empty/1</a></h3>
<div class="spec">
<p><tt>is_empty(G::<a href="#type-graph">graph()</a>) -&gt; boolean()</tt><br></p>
</div><p>Checks if the graph G have any verticies.</p>

<h3 class="function"><a name="modify_vertex-3">modify_vertex/3</a></h3>
<div class="spec">
<p><tt>modify_vertex(G::<a href="#type-graph">graph()</a>, From::<a href="#type-vertex">vertex()</a>, To::<a href="#type-vertex">vertex()</a>) -&gt; ok | {error, <a href="#type-error">error()</a>}</tt><br></p>
</div><p>Convinience funtion. Creates an exact copy of the vertex V1 with name V2 in graph G.
   and deletes the vertex V1.</p>

<h3 class="function"><a name="start-0">start/0</a></h3>
<div class="spec">
<p><tt>start() -&gt; any()</tt></p>
</div>

<h3 class="function"><a name="start-2">start/2</a></h3>
<div class="spec">
<p><tt>start(Type, StartArgs) -&gt; any()</tt></p>
</div>

<h3 class="function"><a name="stats-1">stats/1</a></h3>
<div class="spec">
<p><tt>stats(G) -&gt; any()</tt></p>
</div>

<h3 class="function"><a name="stop-0">stop/0</a></h3>
<div class="spec">
<p><tt>stop() -&gt; any()</tt></p>
</div>

<h3 class="function"><a name="stop-1">stop/1</a></h3>
<div class="spec">
<p><tt>stop(State) -&gt; any()</tt></p>
</div>

<h3 class="function"><a name="tags-2">tags/2</a></h3>
<div class="spec">
<p><tt>tags(G::<a href="#type-graph">graph()</a>, V::<a href="#type-vertex">vertex()</a>) -&gt; [<a href="#type-tag">tag()</a>, ...] | [] | {error, <a href="#type-error">error()</a>}</tt><br></p>
</div><p>Gets all the attributes that belong to a given vertex V in graph G.</p>

<h3 class="function"><a name="tags-3">tags/3</a></h3>
<div class="spec">
<p><tt>tags(G::<a href="#type-graph">graph()</a>, V::<a href="#type-vertex">vertex()</a>, Key::<a href="#type-key">key()</a>) -&gt; {<a href="#type-key">key()</a>, <a href="#type-value">value()</a>} | undefined | {error, <a href="#type-error">error()</a>}</tt><br></p>
</div><p>Gets the value of the attribute K in vertex V of graph G
   Return undefined if there is no such attribute.</p>

<h3 class="function"><a name="vertex_exists-2">vertex_exists/2</a></h3>
<div class="spec">
<p><tt>vertex_exists(G::<a href="#type-graph">graph()</a>, V::<a href="#type-vertex">vertex()</a>) -&gt; boolean()</tt><br></p>
</div><p>Checks is the vertex V exists in graph G.</p>

<h3 class="function"><a name="verticies-1">verticies/1</a></h3>
<div class="spec">
<p><tt>verticies(G::<a href="#type-graph">graph()</a>) -&gt; list() | <a href="#type-error">error()</a></tt><br></p>
</div><p>Returns a list of all verticies of the graph G.
   If the graph is empty, returns an empty list.</p>

<h3 class="function"><a name="verticies-2">verticies/2</a></h3>
<div class="spec">
<p><tt>verticies(G::<a href="#type-graph">graph()</a>, V::<a href="#type-vertex">vertex()</a>) -&gt; list() | {error, <a href="#type-error">error()</a>}</tt><br></p>
</div><p>Returns a list of the verticies of graph G connected to the vertex V.
   If the vertex doesn't have the connections returns an empty list.</p>
