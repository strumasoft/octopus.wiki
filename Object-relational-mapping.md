<h4>Introduction</h4>

<p>
In <strong>octopus</strong> you can define your own types and persist their instances to the underlaying database. 
Two databases are supported: MySQL (via <a href="https://github.com/openresty/lua-resty-mysql" >lua-resty-mysql</a>) 
and PostgreSQL (via <a href="https://github.com/azurewang/lua-resty-postgres" >lua-resty-postgres</a>). 
On top of them a persistence layer is created to map each Lua object to database table row. 
The persistence layer is implemented in the <a href="https://github.com/strumasoft/octopus/tree/master/extensions/orm" >object-relational mapping</a> extension
as module/service called <strong class="selected">database</strong> that can connect, search, add, delete, update,  
execute transactions and finally close the connection to the database. All queries perfomed by the persistence layer 
can serialized to prepared statements by setting the property <strong class="main">usePreparedStatement</strong> to <strong>true</strong>.

</p>

<h4>Type system</h4>

<pre>
<code>
return {
    localizedString = {
        content             =   {type = "string", length = 1000},
        locale              =   {type = "string", length = 2},
    },
    
    country = {
        isocode             =   {type = "string", length = 2, unique = true},
        flag                =   "string",
        currency            =   hasOne("currency", "countries"),
        locale              =   {type = "string", length = 2},
    },

    currency = {
        isocode             =   {type = "string", length = 3, unique = true},
        symbol              =   "string",
        symbolBeforeAmount  =   "boolean",
        countries           =   hasMany("country", "currency")
    },
    
    price = {
        currencyIsocode     =   {type = "string", length = 3},
        value               =   "float",
        net                 =   "boolean",
    },
    
    product = {
        code                =   {type = "string", unique = true},
        name                =   hasMany("localizedString"),
        price               =   "price",
    },
    
    user = {
        email               =   {type = "string", unique = true},
        addresses           =   hasMany("address", "user"),
    },
    
    address = {
        user                =   hasOne("user", "addresses"),
        country             =   "string",
        city                =   "string",
        line1               =   "string",
        line2               =   "string",
    },
}
</code>
</pre>

<p>
Types are arbitrarily defined. They have name (<strong>country</strong>, <strong>price</strong>, <strong>product</strong>)
and properties. New properties can be added to some type or existing can be redefined from every extension. 
Built-in types are <strong class="main">id</strong>, <strong class="main">integer</strong>, 
<strong class="main">float</strong>, <strong class="main">boolean</strong> 
and <strong class="main">string</strong>. You do not need to define property for unique identification, 
<strong>octopus</strong> automatically creates one for you called <strong>id</strong> that have type <strong class="main">id</strong>.
For every type a table is created and all properties that have built-in type are directly mapped to columns in that table.
Every property that have custom type is mapped to new table with name aggregated from both names of the relation 
and holds the 2 primary keys.
</p>

<p>
Cardinality of both ends of the relation can be <strong>one</strong> or <strong>many</strong>, so all 4 table cardinalities
are supported: <strong>one-to-one</strong>, <strong>one-to-many</strong>, <strong>many-to-one</strong> and <strong>many-to-many</strong>.
<br/>
<br/>
If you want the cardinality from one end to be <strong>one</strong> just set property type to <i>type</i> like 
<code>address.user = "user"</code> or use keyword <strong>hasOne</strong> like <code>address.user = hasOne("user")</code>.
If you want the relation to be bidirectional add to <strong>hasOne</strong> the referred type''s property name like 
<code>address.user = hasOne("user", "addresses")</code> and in the referred type add the backward reference 
<code>user.addresses = hasMany("address", "user")</code>.
<br/>
<br/>
If you want the cardinality from one end to be <strong>many</strong> use keyword <strong>hasMany</strong> 
like <code>product.name = hasMany("localizedString")</code> or for bidirectional relation add to <strong>hasMany</strong> 
the referred type''s property name like <code>currency.countries = hasMany("country", "currency")</code> 
and in the referred type add the backward reference <code>country.currency = hasOne("currency", "countries")</code>.
</p>

<h4>The <strong class="selected">database</strong> interface</h4>

You can get to <strong class="selected">database</strong> from every controller/filter/service by just calling
<code>local database = require "database"</code>. It expose only one method called <strong>connect</strong>
for retrieving a database connection. The return value from <strong>connect</strong> can be used to 
perform search, add, delete, update, execute transactions and finally close the connection to the database.

<pre>
<code>
---------------------
-- demo controller --
---------------------

local database = require "database"


local function process (db, data)
    local op = db:operators()
    
    -- do something --
end


local data = {}
local db = database.connect()
local status, err = pcall(process, db, data)
db:close()
</code>
</pre>

<p>
As a best practice, call <code>local db = database.connect()</code> in the beginning of your controller/filter
and pass <code>db</code> as the first argument to all methods and services that use the persistence layer to minimize
the open connections and database error handling. Make sure to wrap the entry point of your controller in a single method
like <code>process</code> and to execute it in protected mode via <strong>pcall</strong> 
like <code>local status, err = pcall(process, db, data)</code>.
</p>

<div class="row doc-row">
    <div class="12u">
        <strong class="main">db:operators()</strong> - return <strong>select</strong> operators
    </div>
    <div class="11u -1u">
        Call <code>local op = db:operators()</code> to get <strong>select</strong> operators 
        like <code>op.equal("foo")</code> or <code>op.like("%bar%")</code>.
    </div>
</div>

<br/>
<div class="row doc-row">
    <div class="12u">
        <strong class="main">db:query(sql, doNotThrow)</strong> - execute query, return response or throw exception
    </div>
    <div class="11u -1u">
        This method is not part of the persistence layer. It is left only for convenience for tasks that realy require 
        writing hard coded SQL: <code>local res = db:query("select version()")</code>. 
        If <strong>doNotThrow</strong> is true return second variable describing the error.
    </div>
</div>

<br/>
<div class="row doc-row">
    <div class="12u">
        <strong class="main">db:close()</strong> - close database connection
    </div>
    <div class="11u -1u">
        After this method is called the database connection becomes stale and no more queries can be executed. 
    </div>
</div>

<br/>
<div class="row doc-row">
    <div class="12u">
        <strong class="main">db:createTable(typeName)</strong> - create table with name <strong>typeName</strong>
    </div>
</div>

<br/>
<div class="row doc-row">
    <div class="12u">
        <strong class="main">db:createAllTables()</strong> - create all required tables for the type system 
    </div>
</div>

<br/>
<div class="row doc-row">
    <div class="12u">
        <strong class="main">db:dropTable(typeName)</strong> - drop table with name <strong>typeName</strong>
    </div>
</div>

<br/>
<div class="row doc-row">
    <div class="12u">
        <strong class="main">db:dropAllTables()</strong> - drop all tables in the database 
    </div>
</div>

<br/>
<div class="row doc-row">
    <div class="12u">
        <strong class="main">db:export()</strong> - export all objects from the database to <strong>import.lua</strong> file in the extensions directory
    </div>
</div>

<br/>
<div class="row doc-row">
    <div class="12u">
        <strong class="main">db:import(import)</strong> - import objects to database, the argument <strong>import</strong> can be either: 
    </div>
    <div class="11u -1u">
        <strong>nil</strong> - then file <strong>import.lua</strong> in the extensions directory will imported.
        <br/>
        <strong>string</strong> - then that module will be required and imported.
        <br/>
        <strong>table</strong> - then the table with objects will be imported.
    </div>
</div>

<br/>
<div class="row doc-row">
    <div class="12u">
        <strong class="main">db:find(proto, references)</strong> - find objects
    </div>
    <div class="11u -1u">
        Search for objects with prototype <strong>proto</strong> with format <code>{type = value}</code> 
        and return a list (can be empty) of found objects or throw exception. 
        Only properties from the built-in types will be populated.
        The argument <strong>references</strong> is also prototype but for properties 
        that will be pre-populated - useful when the searched objects will be directly passed to front end. 
        The result can be ordered by adding orderBy clause after type prototype.
      </div>
</div>
  
<pre>
<code>
-- return product with code p1
return db:find({product = {code = op.equal("p1")}}, {
    "pictures",
    "prices",
    {name = {locale = "en"}}    
})

-- return all product attributes that belongs to all products from category:
--      c1 - manufacturer & size
--      c2 - manufacturer
--      c3 - size
--      c4 - nothing
return db:find({
    productAttribute = {
        values = {
            products = {
                categories = {code = op.equal("c1")}
            }
        }
    }
})

-- return all categories that start with letter <strong>c</strong>
return db:find({category = {code = op.like("c%")}})

-- return all subcategories of <strong>c1</strong>
return db:find({
    category = {
        supercategories = {
            code = op.equal("c1")
        }
    }
})

-- return all products ordered by code and then by id, pre-populate it''s categories
return db:find({
	product = {}, 
	orderBy = {op.asc("code"), op.asc("id")}
	}, {"categories"})

-- return all delivery methods and pre-populate name and description in en locale
local locale = "en"
return db:find({deliveryMethod = {}}, {
	{name = {locale = locale}},
	{description = {locale = locale}},
})
</code>
</pre>

<div class="row doc-row">
    <div class="12u">
        <strong class="main">db:find(pageNumber, pageSize, proto, references)</strong> - find objects 
        in page <strong>pageNumber</strong> with size <strong>pageSize</strong>
    </div>
    <div class="11u -1u">
        The same as <strong class="main">db:find(proto, references)</strong> but adds pagination.
    </div>
</div>

<br/>
<div class="row doc-row">
    <div class="12u">
        <strong class="main">db:find(N, proto, references)</strong> - find first <strong>N</strong> objects
    </div>
    <div class="11u -1u">
        The same as <strong class="main">db:find(proto, references)</strong> but finds first <strong>N</strong> objects
    </div>
</div>

<br/>
<div class="row doc-row">
    <div class="12u">
        <strong class="main">db:findOne(proto, references)</strong> - find only one object
    </div>
    <div class="11u -1u">
        The same as <strong class="main">db:find(proto, references)</strong> but assures that only one object
        will be returned otherwise exception will be thrown: <strong>must be one not none</strong> or
        <strong>must be one not many</strong>
    </div>
</div>

<br/>
<div class="row doc-row">
    <div class="12u">
        <strong class="main">db:count(proto, references)</strong> - count found objects
    </div>
    <div class="11u -1u">
        Similar to <strong class="main">db:find(proto, references)</strong> but just count the found objects.
    </div>
</div>

<br/>
<div class="row doc-row">
    <div class="12u">
        <strong class="main">db:add(proto)</strong> - add object, return it''s unique identifier or throw exception
    </div>
    <div class="11u -1u">
        The format of the <strong>proto</strong> prototype is <code>{type = value}</code>.
    </div>
</div>

<pre>
<code>
local userId = db:add({user = {email = "foo@bar.baz"}}) 
-- if you get error <strong>duplicate key value violates unique constraint "user_email_key"</strong>
-- then change the email, because user email must be unique and <strong>foo@bar.baz</strong> already exists!

local address = {
    user = userId,
    country = "Bulgaria",
    city = "Sofia",
}

local id = db:add({address = address})

return {id = id}, "address" -- syntatic sugar to return it beautiful in the <strong class="selected">Result</strong> tab.
</code>
</pre>

<div class="row doc-row">
    <div class="12u">
        <strong class="main">db:delete(proto)</strong> - delete object
    </div>
    <div class="11u -1u">
        The format of the <strong>proto</strong> prototype is <code>{type = value}</code>.
    </div>
</div>

<pre>
<code>
db:delete({user = {email = "foo@bar.baz"}}) 
</code>
</pre>

<div class="row doc-row">
    <div class="12u">
        <strong class="main">db:update(proto)</strong> - update object
    </div>
    <div class="11u -1u">
        The format of the <strong>proto</strong> prototype is <code>{type = value}</code>.
    </div>
</div>

<pre>
<code>
local userEmail1 = "foo@bar.baz"
local userEmail2 = "qux@bar.baz"

db:delete({user = {email = userEmail1}})
db:delete({user = {email = userEmail2}})


local userId1 = db:add({user = {email = userEmail1}})
local userId2 = db:add({user = {email = userEmail2}})


local address = {
    user = userId1,
    country = "Bulgaria",
    city = "Sofia",
}
db:add({address = address})


address.user = db:findOne({user = {id = op.equal(userId2)}})
db:update({address = address})


return address, "address" -- syntatic sugar to return it beautiful in the <strong class="selected">Result</strong> tab.
</code>
</pre>

<div class="row doc-row">
    <div class="12u">
        <strong class="main">db:transaction(function, ...)</strong> - execute <strong>function</strong> as a transaction
    </div>
    <div class="11u -1u">
        Whenever you need to execute more then one query and to be sure that they will either succeed all as a group
        or nothing happen then you need a transaction! Wrap all required queries in a function and pass it as first argument 
        to <strong class="main">db:transaction</strong> with any extra arguments after the function name. The method will
        either return a response or throw exception.
    </div>
</div>
       
<pre>
<code>
local function f (foo, bar, baz)
    -- do some queries --
end

-- execute transation but do not catch exeption
local res = db:transaction(f, "foo", bar, "baz")

-- execute transation and catch exeption
local status, res = pcall(db.transaction, db, f, "foo", bar, "baz")
</code>
</pre>        