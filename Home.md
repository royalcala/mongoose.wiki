Important thinks, 

Mongoose is a single pattern, that means  when you use the first require('mongoose'), it's create a classe that is transported to all the other require('mongoose') files where you use this directly, and store there all the commands that you call,

if you want more  connection instances databases, you need:
#1.-
var mongoose = require('mongoose')
var conn = mongoose.createConnection('mongodb://localhost/db1');
var conn2 = mongoose.createConnection('mongodb://localhost/db2');
var Schema = new mongoose.Schema({})
var model1 = conn.model('User', Schema);
var model2 = conn2.model('Item', Schema);
model1.find({}, function() {
   console.log("this will print out last");
});
model2.find({}, function() {
   console.log("this will print out first");
});
#2.-