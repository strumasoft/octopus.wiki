<h4>Extension</h4>

<p>
Extension in <strong>octopus</strong> is a set of logically connected files, 
physically aggregated in one single unit. It contains all the modules, controllers, 
filters, javascripts, stylesheets, static files and their configuration.
</p>

<p>
Every extension is made up of two necessary things: configuration 
(<strong class="selected">config.lua</strong>) and source code directory 
(<strong class="selected">src</strong>).
</p>

<p>
The file names and their places inside <strong class="selected">src</strong> directory is up to you. 
<strong style="color: red;">Note</strong> that all file paths in the <strong class="selected">config.lua</strong> are relative to
<strong class="selected">src</strong> directory except those in <strong>config.static</strong> 
and <strong>config.forbidstatic</strong> which are relative to the extension directory.
<br/>
The <code>name</code> parameter in <strong>config.locations</strong>, <strong>config.access</strong>, 
<strong>config.javascripts</strong>, <strong>config.stylesheets</strong>, <strong>config.htmltemplates</strong>, 
<strong>config.tests</strong> and <strong>config.modules</strong> is left for overriding.
</p>

The format of the <strong class="selected">config.lua</strong> is like this:

<pre>
<code>
local config = {} -- extension configuration

config.property = {
    homePageUrl = "/home",
    accountPageUrl = "/account",
    redColor = "red",
}

config.localization = {
    helloMessage = {en = "Hello World", bg = "Здравейте!!!!"}
}

config.locations = {
	{name = "/hello", script = "controllers/HelloWorldController.lua"},
	{name = property.homePageUrl, script = "controllers/HomePageController.lua"},
	{name = property.accountPageUrl, 
	    script = "controllers/AccountPageController.lua", 
	    access = "ShopRedirectOnSessionTimeoutFilter"},
	{name = "/contactUs", 
	    script = "controllers/ContactUsController.lua", 
	    requestBody = true,
	    resolver = "8.8.8.8"},
}

config.access = {
    {name = "ShopRedirectOnSessionTimeoutFilter", script = "filter/ShopRedirectOnSessionTimeoutFilter.lua"},
    {name = "ShopThrowErrorOnSessionTimeoutFilter", script = "filter/ShopThrowErrorOnSessionTimeoutFilter.lua"},
}

config.javascripts = {
	{name = "ProductDetail", script = "widgets/ProductDetail.js"},
	{name = "Error", script = "widgets/Error.js", into = "error.js"},
}

config.stylesheets = {
	{name = "ProductDetail", script = "widgets/ProductDetail.css"},
	{name = "Error", script = "widgets/Error.css", into = "error.css"},
}

config.htmltemplates = {
	{name = "CMSTemplate", script = "widgets/CMSTemplate.html"},
}

config.modules = {
	{name = "shopImport", script = "import.lua"},
	{name = "priceService", script = "modules/PriceService.lua"},
}

config.tests = {
    {name = "testshop", script = "tests.js"}
}

config.parse = {
	{name = "/build/static/nav.css", script = "widgets/nav.css"}
}

config.types = {
    "types.lua"
}

config.static = {
    "static",
}

config.forbidstatic = {
    "secret",
}

return config -- return extension configuration
</code>
</pre>

<br/>
<div class="row doc-row">
    <div class="12u">
        <strong class="main">config.property</strong> - configuration for key/value pairs
    </div>
    <div class="11u -1u">
        Accessible every where in Lua after requiring <strong>property</strong> module: 
        <br/>
        <code>local property = require "property"</code>
        <br/>
        Accessible every where in JS, just call global object <strong>property</strong>.
        <br/>
        Available in the build process when CSS files are aggregated into file, 
        example: <code>{{redColor}}</code>
    </div>
</div>

<br/>
<div class="row doc-row">
    <div class="12u">
        <strong class="main">config.localization</strong> - configuration for localization
    </div>
    <div class="11u -1u">
        Accessible everywhere in Lua after requiring <strong>localization</strong> module: 
        <br/>
        <code>local localization = require "localization"</code>
        <br/>
        Accessible everywhere in JS, just call global object <strong>localization</strong>, example: 
        <br/>
        <code>localization["helloMessage"][vars.locale]</code> 
        or just simpler <code>localize("helloMessage")</code>
    </div>
</div>

<br/>
<div class="row doc-row">
    <div class="12u">
        <strong class="main">config.locations</strong> - configuration for controllers
    </div>
    <div class="11u -1u">
        <div class="row doc-row">
            <div class="12u">
                <strong class="main">name</strong>
            </div>
            <div class="11u -1u">
                Name of controller. 
                This property is for overriding - the last Lua script, from the last extension, will be executed.
            </div>
        </div>
        <div class="row doc-row">
            <div class="12u">
                <strong class="main">script</strong>
            </div>
            <div class="11u -1u">
                Path to Lua file. Relative to <strong class="selected">src</strong> directory.
            </div>
        </div>
        <div class="row doc-row">
            <div class="12u">
                <strong class="main">requestBody</strong>
            </div>
            <div class="11u -1u">
                Force reading the request body data, i.e. read posted form, for more information check 
                <a href="https://github.com/openresty/lua-nginx-module#lua_need_request_body" >lua_need_request_body</a>.
                Value can be either <strong>true</strong> or some string setting max body size like <strong>100k</strong>.
            </div>
        </div>
        <div class="row doc-row">
            <div class="12u">
                <strong class="main">resolver</strong>
            </div>
            <div class="11u -1u">
                Add resolver directive to location, for more information check 
                <a href="http://wiki.nginx.org/HttpCoreModule#resolver" >resolver</a>.
            </div>
        </div>
        <div class="row doc-row">
            <div class="12u">
                <strong class="main">access</strong>
            </div>
            <div class="11u -1u">
                Add access phase handler, for more information check 
                <a href="http://wiki.nginx.org/HttpCoreModule#access_by_lua" >access_by_lua</a>.
                The script works as a filter and it is executed before the main controller.
            </div>
        </div>
    </div>
</div>

<br/>
<div class="row doc-row">
    <div class="12u">
        <strong class="main">config.access</strong> - configuration for filters
    </div>
    <div class="11u -1u">
        <div class="row doc-row">
            <div class="12u">
                <strong class="main">name</strong>
            </div>
            <div class="11u -1u">
                Name of filter. 
                This property is for overriding - the last Lua script, from the last extension, will be executed.
            </div>
        </div>
        <div class="row doc-row">
            <div class="12u">
                <strong class="main">script</strong>
            </div>
            <div class="11u -1u">
                Path to Lua file. Relative to <strong class="selected">src</strong> directory.
            </div>
        </div>
    </div>
</div>

<br/>
<div class="row doc-row">
    <div class="12u">
        <strong class="main">config.javascripts</strong> - configuration for widgets (javascript part)
    </div>
    <div class="11u -1u">
        <div class="row doc-row">
            <div class="12u">
                <strong class="main">name</strong>
            </div>
            <div class="11u -1u">
                Name of widget. 
                This property is for overriding - in the build process when JS files are aggregated into <strong>widgets.js</strong>
                or the file pointed by <strong class="main">into</strong> property, 
                JS files with the same name will be placed one after the other, according to the order of extensions.
            </div>
        </div>
        <div class="row doc-row">
            <div class="12u">
                <strong class="main">script</strong>
            </div>
            <div class="11u -1u">
                Path to JS file. Relative to <strong class="selected">src</strong> directory.
            </div>
        </div>
        <div class="row doc-row">
            <div class="12u">
                <strong class="main">into</strong>
            </div>
            <div class="11u -1u">
                Path to JS file for aggregation. Relative to <strong class="selected">/build/static</strong> directory.
            </div>
        </div>
    </div>
</div>

<br/>
<div class="row doc-row">
    <div class="12u">
        <strong class="main">config.stylesheets</strong> - configuration for widgets (stylesheet part)
    </div>
    <div class="11u -1u">
        <div class="row doc-row">
            <div class="12u">
                <strong class="main">name</strong>
            </div>
            <div class="11u -1u">
                Name of widget. 
                This property is for overriding - in the build process when CSS files are aggregated into <strong>widgets.css</strong>
                or the file pointed by <strong class="main">into</strong> property, 
                CSS files with the same name will be placed one after the other, according to the order of extensions.
            </div>
        </div>
        <div class="row doc-row">
            <div class="12u">
                <strong class="main">script</strong>
            </div>
            <div class="11u -1u">
                Path to CSS file. Relative to <strong class="selected">src</strong> directory.
            </div>
        </div>
        <div class="row doc-row">
            <div class="12u">
                <strong class="main">into</strong>
            </div>
            <div class="11u -1u">
                Path to CSS file for aggregation. Relative to <strong class="selected">/build/static</strong> directory.
            </div>
        </div>
    </div>
</div>

<br/>
<div class="row doc-row">
    <div class="12u">
        <strong class="main">config.htmltemplates</strong> - configuration for widgets (html part)
    </div>
    <div class="11u -1u">
        <div class="row doc-row">
            <div class="12u">
                <strong class="main">name</strong>
            </div>
            <div class="11u -1u">
                Name of widget. 
                This property is for overriding - in the build process when HTML files are aggregated into the <strong>htmltemplates.lua</strong> map 
                the last file, from the last extension, will be placed only.
            </div>
        </div>
        <div class="row doc-row">
            <div class="12u">
                <strong class="main">script</strong>
            </div>
            <div class="11u -1u">
                Path to HTML file. Relative to <strong class="selected">src</strong> directory.
            </div>
        </div>
    </div>
</div>

<br/>
<div class="row doc-row">
    <div class="12u">
        <strong class="main">config.modules</strong> - configuration for modules (a.k.a. services)
    </div>
    <div class="11u -1u">
        <div class="row doc-row">
            <div class="12u">
                <strong class="main">name</strong>
            </div>
            <div class="11u -1u">
                Name of module. 
                This property is for overriding - runtime when module is required, all modules with the same name are loaded 
                and automatically wired from last-to-first, according to the order of extensions, and whole stack of modules is returned.
                This has the same effect as overriding Java beans in Spring.
            </div>
        </div>
        <div class="row doc-row">
            <div class="12u">
                <strong class="main">script</strong>
            </div>
            <div class="11u -1u">
                Path to Lua file. Relative to <strong class="selected">src</strong> directory.
            </div>
        </div>
    </div>
</div>

<br/>
<div class="row doc-row">
    <div class="12u">
        <strong class="main">config.tests</strong> - configuration for tests
    </div>
    <div class="11u -1u">
        <div class="row doc-row">
            <div class="12u">
                <strong class="main">name</strong>
            </div>
            <div class="11u -1u">
                Name of test. 
                This property is for overriding - the last JS file, from the last extension, will be executed.
            </div>
        </div>
        <div class="row doc-row">
            <div class="12u">
                <strong class="main">script</strong>
            </div>
            <div class="11u -1u">
                Path to JS file. Relative to <strong class="selected">src</strong> directory.
            </div>
        </div>
    </div>
</div>

<br/>
<div class="row doc-row">
    <div class="12u">
        <strong class="main">config.parse</strong> - configuration for parsing
    </div>
    <div class="11u -1u">
        <div class="row doc-row">
            <div class="12u">
                <strong class="main">name</strong>
            </div>
            <div class="11u -1u">
                URL to access the parsed file. 
                This property is also left for overriding - the last file, from the last extension, will be parsed only.
            </div>
        </div>
        <div class="row doc-row">
            <div class="12u">
                <strong class="main">script</strong>
            </div>
            <div class="11u -1u">
                Path to file to parse. Relative to <strong class="selected">src</strong> directory.
            </div>
        </div>
    </div>
</div>

<br/>
<div class="row doc-row">
    <div class="12u">
        <strong class="main">config.types</strong> - configuration for <a href="/octopus/documentation?doc=orm">type system</a>
    </div>
    <div class="11u -1u">
        List of type configuration files. Relative to <strong class="selected">src</strong> directory.
    </div>
</div>

<br/>
<div class="row doc-row">
    <div class="12u">
        <strong class="main">config.static</strong> - configuration for static folders
    </div>
    <div class="11u -1u">
        List of static folders. Relative to the extension directory.
    </div>
</div>

<br/>
<div class="row doc-row">
    <div class="12u">
        <strong class="main">config.forbidstatic</strong> - configuration for forbidden static folders
    </div>
    <div class="11u -1u">
        List of forbidden static folders. Relative to the extension directory.
    </div>
</div>

<br/><br/>
So, the directory structure look like this:

<pre>
<code>
<i>extension-name</i>
    config.lua
    src
        controllers
            HelloWorldController.lua
            HomePageController.lua
            AccountPageController.lua
            ContactUsController.lua
        modules
            PriceService.lua
        widgets
            CMSTemplate.html
            Error.css
            Error.js
            ProductDetail.css
            ProductDetail.js
            nav.css
        import.lua
        types.lua
        tests.js
    static
    secret
</code>
</pre>