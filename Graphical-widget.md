<h4>Graphical widget</h4>
<p>
Widgets are the main graphical components in <strong>octopus</strong>. 
They can be defined, overriden an placed everywhere on the page. 
They consist of javascript file and optional stylesheet file.
</p>
<p>
Widgets can also have pure html representation in the form of backend templates - see extension configuration 
for <strong>config.htmltemplates</strong>. 
</p>

<h4>How to define a widget</h4>
<p>
Widget is defined inside <strong class="selected">src</strong> directory and needs to be declared
in <strong>config.javascripts</strong> and <strong>config.stylesheet</strong> (if necessary)
in <strong class="selected">config.lua</strong> file.

<pre>
<code>
Widget.Product = function (products) {
    var data = {products: products}
    
	this.data = data
	this.html = parse(function(){/*!
	    &lt;div class="row"&gt;
	        {{? products.length &gt; 0
	            &lt;div class="12u"&gt;
	                {{# products[i]
    			    {{products[i].code}}
    			}}#
    		    &lt;/div&gt;
    		}}?
    	    &lt;/div&gt;
        */}, data)
}

Widget.Product.prototype = {
	constructor: Widget.Product
}
</code>
</pre>

</p>

<p>
Technically speaking widget is a javascript type that defines one main property called <code>html</code> 
that holds the parsed template (much like the <code>.jsp</code> template in java) from the input data. 
Here we keep also the input data for reference.
</p>

<h4>The <strong class="selected">parse</strong> language</h4>

The <strong class="selected">parse</strong> language is actually a function 
inside <code>extensions/core/src/js/parse.js</code> which parses the input string, 
defined inside the anonymous functon <code>function(){/*! */}</code> with the input data.

<br/>

The <strong class="selected">parse</strong> function has 3 modes of operation:
<strong class="selected">REPLACE</strong>, <strong class="selected">CONDITION</strong> 
and <strong class="selected">CYCLE</strong>.

<br/>
<br/>

<strong class="selected">REPLACE</strong> tries to replace the <i>keyword</i> inside <code>{{ }}</code> 
with the actual value from the input data, by evaluating <code>data.<i>keyword</i></code>.
If you want to evaluate external expression, outside input data, precede expression with <code>@</code>.
If some expression with or without <code>@</code> fails then nothing is shown for this expression 
(only the error is loged in the javascript console) and <strong class="selected">parse</strong> continues execution.

<pre>
<code>
{{product.code}}                          // 123
{{@ data.product.code}}                   // 123
{{@ Widget.guid()}}                       // c24f7f1f-b504-423b-9800-9d4c92d53b82
{{@ "Hello world!".substring(5, 11)}}     // world
{{@ throw "Error"}}                       // 
</code>
</pre>

<strong class="selected">CONDITION</strong> tries to check if condition is correct, so 
<strong class="selected">parse</strong> can continues execution the inner block. 
Expression preceded with <code>@</code> has the same meaning as in <strong class="selected">REPLACE</strong>.
<strong style="color: red;">Note</strong> the proper nesting of <strong class="selected">CONDITION</strong> blocks!

<pre>
<code>
{{? age > 10 || ( name == "ivan" )
    {{?? product.code == "123"
        {{???@ data.product.price > 0
        
        }}???
    }}??
}}?
</code>
</pre>

<strong class="selected">CYCLE</strong> tries to iterate over a collection. It defines an index
inside <code>[]</code> which is used to index the collction in the inner block. If collction is non existing
or there is other problem with it, the inner block is skipped.
<strong style="color: red;">Note</strong> the proper nesting of <strong class="selected">CYCLE</strong> blocks!

<pre>
<code>
{{# orders[i]
    {{orders[i].code}}
    
    {{## orders[i].products[j]
        {{orders[i].products[j].code}}
    }}##
}}#
</code>
</pre>

<h4>Integration with controllers</h4>

The integration with controller happens in the <strong class="selected">baseline</strong> extension, 
where the predefined template <strong>BaselineHtmlTemplate</strong> is defined. 
We also have a lua version of the the <strong class="selected">parse</strong> function that only supports 
<strong class="selected">REPLACE</strong>. The next big thing is <a href="http://skel.io" >skel</a>. 
Skel is a lightweight framework for building responsive sites and web apps.
More precisely, skel adds the notation of rows, aggregated in container. 
That process is also automated with <code>Widget.setContainerToPage</code> 

<pre>
<code>
ngx.say(parse(require("BaselineHtmlTemplate"), {
    title = data.title,
    externalJS = [[
    	&lt;script type="text/javascript" src="/baseline/static/js/init-shop.js"&gt;&lt;/script&gt;
    ]],
    externalCSS = [[
    	&lt;link href="/favicon.ico" rel="shortcut icon" type="image/vnd.microsoft.icon" /&gt;
    ]],
    initJS = parse([[
    	var vars = {}
    	
    	vars.locale = {{locale}}
    	
    	Widget.setHeader(new Widget.Header())
        Widget.setContainerToPage([
                [
        	    {size: "12u", widget: "&lt;h3&gt;Do not miss our offers!&lt;/h3&gt;"},
        	    {size: "12u", widget: new Widget.BigBanner({{bigPictures}})},
        	    {size: "12u", rows: [
                        [
                            {size: "6u", widget: new Widget.SmallBanner({{smallPictures1}})},
                            {size: "6u", widget: new Widget.SmallBanner({{smallPictures2}})}
                        ]
                    ]}
        	],
        	[
        	    {size: "12u", widget: new Widget.Error({{error}})}
        	],
        	[
        	    {size: "9u -3u", medium: "8u -4u", small: "12u", widget: new Widget.ProductDetail({{product}})}
        	],
        	[
        	    {size: "3u", small: "12u", widget: new Widget.ProductAttributeFilter({{productAttributes}})},
        	    {size: "9u", small: "12u", widget: new Widget.ProductsGrid({{products}})}
        	]
    	])
        Widget.setFooter(new Widget.Footer())
    ]], json.encodeProperties(data))
}))
</code>
</pre>