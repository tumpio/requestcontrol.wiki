<h2 id="request-control-rule-explained">Request Control Rule explained</h2>
<p>Request Control Rule consists of <em>request pattern</em>, <em>request types</em> and <em>rule action</em>. Requests that match a pattern of an active rule, will be intercepted taking the action of the rule.</p>
<h2 id="request-pattern">Request Pattern</h2>
<p>Request pattern has three parts: <em>scheme</em>, <em>host</em> and <em>path</em>. Rule can include one to many request patterns.</p>
<h3 id="scheme">Scheme</h3>
<p>Scheme matches the protocol of the request URL. The following schemes are supported.</p>
<table>
<tbody>
<tr class="odd">
<td align="left"><em>http</em></td>
<td align="left">Match a http scheme.</td>
</tr>
<tr class="even">
<td align="left"><em>https</em></td>
<td align="left">Match a https scheme.</td>
</tr>
<tr class="odd">
<td align="left"><em>http/https</em></td>
<td align="left">Match both http and https schemes.</td>
</tr>
</tbody>
</table>
<h3 id="host">Host</h3>
<p>Host matches the host of the request URL. It can be in one of the following forms.</p>
<table>
<tbody>
<tr class="odd">
<td align="left"><em>www.example.com</em></td>
<td align="left">Match a complete host.</td>
<td></td>
</tr>
<tr class="even">
<td align="left"><em>*.example.com</em></td>
<td align="left">Match the given host and any of its subdomains.</td>
<td>Will match any subdomain of example.com e.g. <em><strong>www</strong>.example.com</em>, <em><strong>good</strong>.example.com</em></td>
</tr>
<tr class="odd">
<td align="left"><em>www.example.*</em></td>
<td align="left">Match the given host and all of the listed top-level domains. (can be combined with the subdomain matching)</td>
<td>Write the top-level domains to the top-level domain name list (e.g. <em>com</em>, <em>org</em>).</td>
</tr>
<tr class="even">
<td align="left"><em>*</em></td>
<td align="left">Match any host.</td>
<td></td>
</tr>
</tbody>
</table>
<h3 id="path">Path</h3>
<p>Path matches the request URL path. Path may subsequently contain any combination of &quot;*&quot; wildcard and any of the characters that are allowed in URL paths. The &quot;*&quot; wildcard matches any portion of path and may appear more than once. Below is examples for using path patterns.</p>
<table>
<tbody>
<tr class="odd">
<td align="left">*</td>
<td align="left">Match any path.</td>
</tr>
<tr class="even">
<td align="left"><em>path/a/b/</em></td>
<td align="left">Match exact path &quot;path/a/b/&quot;.</td>
</tr>
<tr class="odd">
<td align="left"><em>*b*</em></td>
<td align="left">Match path that contains a component &quot;b&quot; somewhere in the middle.</td>
</tr>
</tbody>
</table>
<h2 id="request-types">Request Types</h2>
<p>Filter requests based on the type of a request. A type represents the requested resource. Rule can apply from one to many types or any type. All possible types are listed below.</p>
<ul>
<li>Document</li>
<li>Embedded document</li>
<li>Stylesheet</li>
<li>Script</li>
<li>Image</li>
<li>Object</li>
<li>Plugin</li>
<li>XMLHttpRequest</li>
<li>XBL</li>
<li>XSLT</li>
<li>Ping</li>
<li>Beacon</li>
<li>XML DTD</li>
<li>Font</li>
<li>Media</li>
<li>WebSocket</li>
<li>CSP report</li>
<li>Imageset</li>
<li>Web Manifest</li>
<li>Other</li>
<li>Any Type</li>
</ul>
<h2 id="rule-action">Rule Action</h2>
<p>There are four types of rule actions.</p>
<table>
<tbody>
<tr class="odd">
<td align="left"><img src="/icons/icon-filter@19.png" /></td>
<td align="left">Filter Requests</td>
<td align="left">Any request that matches a filter rule will be filtered according the filter rule configuration. With URL redirection filtering the request is taken directly to the contained redirect URL. With URL parameters trimming the configured URL parameters will be removed from requests.</td>
</tr>
<tr class="even">
<td align="left"><img src="/icons/icon-block@19.png" /></td>
<td align="left">Block Requests</td>
<td align="left">Any request that matches a block rule will be cancelled before it is made.</td>
</tr>
<tr class="odd">
<td align="left"><img src="/icons/icon-redirect@19.png" /></td>
<td align="left">Redirect Requests</td>
<td align="left">Any request that matches a redirect rule will be redirected to the configured redirect URL.</td>
</tr>
<tr class="even">
<td align="left"><img src="/icons/icon-whitelist@19.png" /></td>
<td align="left">Whitelist Requests</td>
<td align="left">Any requests that match a whitelist rule will be processed normally without taking any action of any other matched rules.</td>
</tr>
</tbody>
</table>
<h2 id="rule-priorities">Rule priorities</h2>
<p>Rules have following priorities:</p>
<ol style="list-style-type: decimal">
<li>Whitelist rule</li>
<li>Block rule</li>
<li>Redirect rule</li>
<li>Filter rule</li>
</ol>
<p>Whitelist rules have the highest priority and they revoke all other rules. Next are block rules and they revoke redirect and filter rules. Finally redirect rules will be applied before filter rules. If more than one redirect or filter rule matches a single request they will all be applied one by one.</p>
<h2 id="matching-all-urls">Matching all URLs</h2>
<p>The request pattern can be set to a global pattern that matches all URLs under the supported schemes (&quot;http&quot; or &quot;https&quot;). The global request pattern is enabled by checking the Any URL button.</p>
<h2 id="trimming-url-parameters">Trimming URL parameters</h2>
<p>Filter rules supports URL query parameter trimming. URL parameters are commonly used in redirection tracking as a method to analyze the origin of traffic. Trimmed URL parameters are defined either as literal strings with support for &quot;*&quot; wildcard or using regular expression patterns. Below is examples of parameter trimming.</p>
<table>
<tbody>
<tr class="odd">
<td>utm_source</td>
<td align="left">Trim any &quot;utm_source&quot; param</td>
</tr>
<tr class="even">
<td>utm_*</td>
<td align="left">Trim any param starting with &quot;utm_&quot;</td>
</tr>
<tr class="odd">
<td>/[0-9]+/</td>
<td align="left">Trim any param containing only digits</td>
</tr>
</tbody>
</table>
<h2 id="redirect-using-pattern-capturing">Redirect using pattern capturing</h2>
<p>There are two ways for redirecting requests based on the original request. The first way is to use parameter expansion that includes writing the redirection URL but using some patterns from the original request. The second way is to use a single or multiple instructions to override parts of the original request (e.g. instruct requests to redirect to a different port).</p>
<h3 id="parameter-expansion">Parameter expansion</h3>
<pre><code>{parameter}</code></pre>
<p>Access a named parameter of original request. Available named parameters are listed at the end of this section.</p>
<p>Parameter expansion supports the following string manipulation formats:</p>
<h4 id="substring-extraction">Substring extraction</h4>
<pre><code>{parameter:offset:length}</code></pre>
<p>Include only a part of the expanded parameter. Offset determines the starting position. It begins from 0 and can be a negative value counting from the end of the string.</p>
<h4 id="substring-replacing">Substring replacing</h4>
<pre><code>{parameter/pattern/replacement}</code></pre>
<p>Replace a matched substring in the extracted parameter. Pattern is written in regular expression.</p>
<h4 id="combining-manipulation-rules">Combining manipulation rules</h4>
<pre><code>{parameter(manipulation1)|(manipulation2)|...|(manipulationN)}</code></pre>
<p>All the string manipulation rules can be chained using a &quot;|&quot; pipe character. The output is the result of the manipulations chain.</p>
<h4 id="examples">Examples</h4>
<table>
<tbody>
<tr class="odd">
<td align="left">https://{hostname}/some/new/path</td>
<td align="left">Uses the hostname of the original request.</td>
</tr>
<tr class="even">
<td align="left">https://{hostname::-3|/\.co$/.com}/some/new/path</td>
<td align="left">Uses the hostname of the original request but manipulates its length by three cutting it from the end and replaces &quot;.co&quot; with &quot;.com&quot;.</td>
</tr>
</tbody>
</table>
<h3 id="redirect-instructions">Redirect instructions</h3>
<pre><code>[parameter=value]</code></pre>
<p>Modify the original request. Available named parameters are listed at the end of this section.</p>
<h4 id="examples-1">Examples</h4>
<table>
<tbody>
<tr class="odd">
<td align="left">[port=8080]</td>
<td align="left">Redirects the original request to a port 8080.</td>
</tr>
<tr class="even">
<td align="left">[port=8080][hostname=localhost]</td>
<td align="left">Redirects the original request to a port 8080 of localhost.</td>
</tr>
</tbody>
</table>
<h3 id="list-of-named-parameters">List of named parameters</h3>
<p>Names of the supported parameters and their example outputs are listed in below table.</p>
<p>Example address used for input:</p>
<pre><code>https://www.example.com:8080/some/path?query=value#hash</code></pre>
<table>
<thead>
<tr class="header">
<th align="left">Name</th>
<th align="left">Output</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">protocol</td>
<td align="left">https:</td>
</tr>
<tr class="even">
<td align="left">hostname</td>
<td align="left">www.example.com</td>
</tr>
<tr class="odd">
<td align="left">port</td>
<td align="left">8080</td>
</tr>
<tr class="even">
<td align="left">pathname</td>
<td align="left">/some/path</td>
</tr>
<tr class="odd">
<td align="left">search</td>
<td align="left">?query=value</td>
</tr>
<tr class="even">
<td align="left">hash</td>
<td align="left">#hash</td>
</tr>
<tr class="odd">
<td align="left">host</td>
<td align="left">www.example.com:8080</td>
</tr>
<tr class="even">
<td align="left">origin</td>
<td align="left">https://www.example.com:8080</td>
</tr>
<tr class="odd">
<td align="left">href</td>
<td align="left">https://www.example.com:8080/some/path?query=value#hash</td>
</tr>
</tbody>
</table>
<p>This help page is build upon the material of the following MDN wiki documents and is licenced under <a href="http://creativecommons.org/licenses/by-sa/2.5/">CC-BY-SA 2.5</a>.</p>
<ol style="list-style-type: decimal">
<li><a href="https://developer.mozilla.org/en-US/Add-ons/WebExtensions/Match_patterns">Match patterns</a> by <a href="https://developer.mozilla.org/en-US/Add-ons/WebExtensions/Match_patterns$history">Mozilla Contributors</a> is licensed under <a href="http://creativecommons.org/licenses/by-sa/2.5/">CC-BY-SA 2.5</a>.</li>
<li><a href="https://developer.mozilla.org/en-US/Add-ons/WebExtensions/API/webRequest/ResourceType">webRequest.ResourceType</a> by <a href="https://developer.mozilla.org/en-US/Add-ons/WebExtensions/Match_patterns$history">Mozilla Contributors</a> is licensed under <a href="http://creativecommons.org/licenses/by-sa/2.5/">CC-BY-SA 2.5</a>.</li>
<li><a href="https://developer.mozilla.org/en-US/docs/Web/API/URL">URL</a> by <a href="https://developer.mozilla.org/en-US/Add-ons/WebExtensions/Match_patterns$history">Mozilla Contributors</a> is licensed under <a href="http://creativecommons.org/licenses/by-sa/2.5/">CC-BY-SA 2.5</a>.</li>
</ol>
