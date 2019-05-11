https://stackoverflow.com/questions/32906467/mongoose-multiple-connections

https://stackoverflow.com/questions/19474712/mongoose-and-multiple-database-in-single-node-js-project

https://mongoosejs.com/docs/connections.html

Important thinks, 

Mongoose is a single pattern, that means  when you use the first require('mongoose'), it's create a classe that is transported to all the other require('mongoose') files where you use this directly, and store there all the commands that you call,

if you want more  connection instances databases, you need:
# 1.-
https://stackoverflow.com/questions/32906467/mongoose-multiple-connections
```
Currently I have this code for my connection mongoose.js:

var mongoose = require('mongoose');
var uriUtil = require('mongodb-uri');
var mongodbUri = 'mongodb://localhost/db_name';
var mongooseUri = uriUtil.formatMongoose(mongodbUri);
mongoose.connect(mongooseUri);
module.exports = mongoose;
File that requires the connection is test.js:

var mongoose = require('../model/mongoose');
var schema = mongoose.Schema({...});
```
# 2.-
***
https://stackoverflow.com/questions/19474712/mongoose-and-multiple-database-in-single-node-js-project

One thing you can do is, you might have subfolders for each projects. So, install mongoose in that subfolders and require() mongoose from own folders in each sub applications. Not from the project root or from global. So one sub project, one mongoose installation and one mongoose instance.
```
-app_root/
--foo_app/
---db_access.js
---foo_db_connect.js
---node_modules/
----mongoose/
--bar_app/
---db_access.js
---bar_db_connect.js
---node_modules/
----mongoose/
In foo_db_connect.js

var mongoose = require('mongoose');
mongoose.connect('mongodb://localhost/foo_db');
module.exports = exports = mongoose;
In bar_db_connect.js

var mongoose = require('mongoose');
mongoose.connect('mongodb://localhost/bar_db');
module.exports = exports = mongoose;
In db_access.js files

var mongoose = require("./foo_db_connect.js"); // bar_db_connect.js for bar app
Now, you can access multiple databases with mongoose.
```

***