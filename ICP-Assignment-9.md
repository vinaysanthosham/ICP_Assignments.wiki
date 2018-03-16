Welcome to ASE ICP Assignment 9 WIKI page!!!

Name: Vinay Santhosham

Class Id: 32

LabId: 7-2

Mail-id: vsvzw@mail.umkc.edu

Professor: Yug Yung Lee

### Task of this assignment is to create a document , insert data and retrieval of data from MongoDB


--> The following screenshot displays registering into mLab account.

![](https://github.com/vinaysanthosham/ICP_Assignments/blob/master/ICP9/Documentation/mongoDBaccount.JPG)

--> The following screenshot displays logging into the mLab account.

![](https://github.com/vinaysanthosham/ICP_Assignments/blob/master/ICP9/Documentation/login.JPG)

--> The following screenshot displays adding of collection (user) for the database asespring18.

![](https://github.com/vinaysanthosham/ICP_Assignments/blob/master/ICP9/Documentation/addeduser.JPG)

--> The following screenshot displays enabling of restful API.

![](https://github.com/vinaysanthosham/ICP_Assignments/blob/master/ICP9/Documentation/enablingrestapi.JPG)

## DB Connection:

The following screenshot displays how the connection is established when we run the Connection .js file and it shows that connected has been made in the console.

![](https://github.com/vinaysanthosham/ICP_Assignments/blob/master/ICP9/Documentation/connectingDB.JPG)

Code snippet for mongoDB connection.

`var MongoClient = require('mongodb').MongoClient;
var assert = require('assert');
var url = 'mongodb://dbuser:admin@ds215089.mlab.com:15089/aseaspring18';
MongoClient.connect(url, function(err, db) {
  assert.equal(null, err);
  console.log("Connected correctly to server.");
  db.close();
});`


The following screenshot displays how the insertion of data is made when we run insert .js file and it displays the data is inserted.

![](https://github.com/vinaysanthosham/ICP_Assignments/blob/master/ICP9/Documentation/runningdatainsert.JPG)

The following screenshot displays the data inserted in the DB.

![](https://github.com/vinaysanthosham/ICP_Assignments/blob/master/ICP9/Documentation/insertingofdata.JPG)

Code snippet for insertion of data.

`var MongoClient = require('mongodb').MongoClient;
var assert = require('assert');
var url = 'mongodb://dbuser:admin@ds215089.mlab.com:15089/aseaspring18';
//var url = 'mongodb://marmik:2621@ds051923.mlab.com:51923/demo';
var insertDocument = function(db, callback) {
    db.collection('user').insertMany( [{
        "userId" : 16264245,
        "fname" : "Vinay",
        "lname" : "Santhosham",
        "city" : "Kansas City",
        "contact" : "8166738193"
    },{
        "userId" : 16264246,
        "fname" : "Vinay1",
        "lname" : "Santhosham",
        "city" : "Kansas City",
        "contact" : "8166738192"
    },
        {
            "userId" : 16264247,
            "fname" : "Vinay2",
            "lname" : "Santhosham",
            "city" : "Kansas City",
            "contact" : "8166738191"
        },
    {
        "userId" : 16264248,
        "fname" : "Vinay3",
        "lname" : "Santhosham",
        "city" : "Kansas City",
        "contact" : "8166738190"
    }], function(err, result) {
        assert.equal(err, null);
        console.log("Inserted a document into the user collection.");
        callback();
    });
};
MongoClient.connect(url, function(err, db) {
    assert.equal(null, err);
    insertDocument(db, function() {
        db.close();
    });
});`

The following screenshot displays how the search with phone number is made and the result is displayed in the console.

![](https://github.com/vinaysanthosham/ICP_Assignments/blob/master/ICP9/Documentation/searchdatawithphonenum.JPG)

Code snippet to search the data.

`var MongoClient = require('mongodb').MongoClient;
var assert = require('assert');
var url = 'mongodb://dbuser:admin@ds215089.mlab.com:15089/aseaspring18';
var findUser = function(db, callback) {
    var cursor =db.collection('user').find( );
    cursor.each(function(err, doc) {
        assert.equal(err, null);
        if (doc != null) {
            console.log(doc);
        } else {
            callback();
        }
    });
};
var findUserwithContact = function(db,callback) {
    var cursor = db.collection('user').find({"contact":"8166738193"});
    cursor.each(function(err,doc) {
        assert.equal(err,null);
        if(doc != null)
        {
            console.log("User ID: " + doc.userId);
            console.log("First Name: " + doc.fname);
            console.log("Last Name: " + doc.lname);
            console.log("City: " + doc.city);
        }
    });
}
MongoClient.connect(url, function(err, db) {
    assert.equal(null, err);
    findUserwithContact(db, function() {
        db.close();
    });
});`

