<h4>User service</h4>

Security extension defines <strong>user</strong>, <strong>group</strong> and <strong>permission</strong> types. 
Based on them <strong>user service</strong> implements authentication and authorization of users.

<div class="row doc-row">
    <div class="12u">
        <strong class="main">userService.authenticate(db, email, password)</strong>
    </div>
    <div class="11u -1u">
        Authenticate user with email and password against the database, return the user on success or nil on failure.
    </div>
</div>

<br/>
<div class="row doc-row">
    <div class="12u">
        <strong class="main">userService.authenticatedUser(db)</strong>
    </div>
    <div class="11u -1u">
        Return the authenticated user based on cookie token or return nil on failure.
    </div>
</div>

<br/>
<div class="row doc-row">
    <div class="12u">
        <strong class="main">userService.authorize(db, user, permissions, groups)</strong>
    </div>
    <div class="11u -1u">
        Check if user is authorized with the given permissions and/or groups.
    </div>
</div>

<br/>
<div class="row doc-row">
    <div class="12u">
        <strong class="main">userService.setToken(db, user)</strong>
    </div>
    <div class="11u -1u">
        Set user token in cookie.
    </div>
</div>

<br/>
<div class="row doc-row">
    <div class="12u">
        <strong class="main">userService.register(db, email, password)</strong>
    </div>
    <div class="11u -1u">
        Register user with email and password in the database, throw exception on failure.
    </div>
</div>

<br/>
<h4>Security filter</h4>

Security in <strong>octopus</strong> is implemented as <strong>access phase handler</strong>. 
You need to have location, implemented by controller, protected by access filter:

<pre>
<code>
config.access = {
    {
        name = "ShopThrowErrorOnSessionTimeoutFilter", 
        script = "filter/ShopThrowErrorOnSessionTimeoutFilter.lua"
    },
    {
        name = "ShopRedirectOnSessionTimeoutFilter", 
        script = "filter/ShopRedirectOnSessionTimeoutFilter.lua"
    },
}
config.location = {
    {
        name = "/account", 
        script = "controller/account/AccountPageController.lua", 
        access = "ShopRedirectOnSessionTimeoutFilter"
    },
    {
        name = "/account/addUpdateAddress", 
        requestBody = true, 
        script = "controller/account/AccountAddUpdateAddressController.lua", 
        access = "ShopThrowErrorOnSessionTimeoutFilter"
    },
}
</code>
</pre>

Two practical example exists, one to <strong class="selected">throw error</strong> on session time out:

<pre>
<code>
ngx.status = ngx.HTTP_FORBIDDEN
ngx.say("ERROR: user not logged in")
ngx.exit(ngx.HTTP_OK)
</code>
</pre>

and the other to <strong class="selected">redirect</strong> to login page on session time out:

<pre>
<code>
ngx.redirect("/login")
ngx.exit(ngx.HTTP_OK)
</code>
</pre>

<br/>
<h4>Example: Register user</h4>
<pre>
<code>
local userService = require "userService"
local database = require "database"

local db = database.connect()
userService.register(db, "test@test.com", "test")
</code>
</pre>

<br/>
<h4>Dependencies</h4>
<p>
<a href="https://github.com/strumasoft/octopus/wiki/Object-relational-mapping" >Object-relational mapping</a>
</p>