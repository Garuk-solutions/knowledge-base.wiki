# MYSQL Training

1. Create a SCHEMA

2. Create a TABLE called `users`

3. INSERT 5 users


## How to interact with the database using nodejs

1. Install the mysql package

```

npm install mysql

```

2. Create a connection to the database

```

var mysql = require('mysql');

```


Example:

```

var mysql = require('mysql');
var app = require('express')();

var connection = mysql.createConnection({
    host: 'localhost',
    user: 'root',
    password: 'BlueRedOrange2000*2023@123',
    database: 'OLEX3',
    port: 3306
});

connection.connect(function (err) {
    if (err) {
        console.log('Error connecting to Db');
        return;
    }
    console.log('Connection established');
});



app.use(express.json());

app.get('/', function (req, res) {
    res.send('Hello World');
});


app.get('/users', function (req, res) {
    connection.query('SELECT * FROM users', function (err, rows, fields) {
        if (err) throw err;
        res.send(rows);
    });
});

app.listen(3000, function () {
    console.log('Example app listening on port 3000!');
});


```