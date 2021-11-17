# Description
This page explains all the methods that the Allotment class uses.

## selectAllAllotments()

### Description
This method returns all the allotments in the SQL database. This is a get method for the URL `/allotments`.

### Input and Output
This method has no input.

Sample output: ***Status Code 200***

```
    [
      {
        "id": 1,
        "x_coordinate": 1,
        "y_coordinate": "A"
      },
      {
        "id": 2,
        "x_coordinate": 1,
        "y_coordinate": "B"
      }
    ]
```

### AllotmentController
The method getAllAllotments() calls the getAllAllotments() method from the AllotmentService class. No parameters are passed in. The method returns a list of Allotment objects. There is no additional logic.
```
    @GetMapping
    public List<Allotment> getAllAllotments() {
        return allotmentService.getAllAllotments();
    }
```

### AllotmentService
The method getAllAllotments() calls the selectAllAllotments() method from the AllotmentDAO interface. No parameters are passed in. The method returns a list of Allotment objects. There is no additional logic.
```
    public List<Allotment> getAllAllotments() {
        return allotmentDAO.selectAllAllotments();
    }
```

### AllotmentDAO
The interface method selectAllAllotments() takes in no parameters and returns a list of Allotment objects. The only implementation is on the AllotmentDatabaseAccessService class.
```
    List<Allotment> selectAllAllotments();
```

### AllotmentDatabaseAccessService
The method selectAllAllotments() takes in no parameters and returns a list of Allotment objects. The SQL query returns a table of all the entries from the allotments table.
```
    @Override
    public List<Allotment> selectAllAllotments() {
        String sql = """
                SELECT * 
                FROM allotments;
                """;
        var allotments = jdbcTemplate.query(sql, rowMapper);
        return allotments;
    }
```

The method uses a rowMapper. The rowMapper constructs a new Allotment object using each row of the SQL table.
```
    RowMapper rowMapper = new RowMapper() {
        @Override
        public Object mapRow(ResultSet rs, int rowNum) throws SQLException {
            Allotment allotment = new Allotment(rs.getInt("id"),rs.getInt("x_coordinate"),rs.getString("y_coordinate"));
            return allotment;
        }
    };
```

## selectAllotmentById(int id)

### Description
This method returns an allotment with a given ID from the SQL database. This is a GET method for the URL `allotments/{id}`.

### Input and Output
This method has an integer id input to find the allotment with that integer id.

Sample output: ***Status code 200***

```
    {
      "id": 1,
      "x_coordinate": 1,
      "y_coordinate": "A"  
    }
```

### AllotmentController
The method getAllotmentById() calls the selectAllotmentById() method from the AllotmentService class. The Integer id is passed in. The method returns an Allotment object as an optional. There is no additional logic.
```
    @GetMapping("{id}")
    public Optional<Allotment> getAllotmentById(@PathVariable("id") int id) {
        return allotmentService.getAllotmentById(id);
    }
```

### AllotmentService
The method selectAllotmentById() calls the selectAllotmentById() method from the AllotmentDAO interface. The Integer id is passed in. The method returns an Allotment object as an Optional.

If the interface returns an empty Optional, the method throws a ResourcesNotFoundException. This is a 404 error that says that the Allotment with the id is not found.
```
    public Optional<Allotment> getAllotmentById(int id) {
        if (allotmentDAO.selectAllotmentById(id).isEmpty()){
            throw new ResourcesNotFoundException("Allotment with the id " + id + " not found");
        }
        return allotmentDAO.selectAllotmentById(id);
    }
```

### AllotmentDAO
The interface method selectAllotmentById(int id) takes in one parameters and returns an Allotment object with the specific id. The only implementation is on the AllotmentDatabaseAccessService class.

```
    Optional<Allotment> selectAllotmentById(int id);
```

### AllotmentDatabaseAccessService
The method selectAllotmentById() takes in an Integer id and returns an Allotment object as an Optional. The SQL query returns all the rows for the entry with the given ID in the allotments table. The query finds the first entry with the given ID and returns it as an Optional.
```
    @Override
    public Optional<Allotment> selectAllotmentById(int id) {
        String sql = """
                SELECT *
                FROM allotments
                WHERE id = ?;
                """;
        return jdbcTemplate.query(sql, rowMapper, id).stream().findFirst();
    }
```

## CreateAllotment()

### Description
This method inserts an allotment into the SQL database. This is a POST method for the URL `/allotments`.

### Input and Output
Sample input: When passing in a new allotment, id should be null/not included as this property is not passed to the database. It is auto-generated by the database.
```
    {
      "x_coordinate": 1,
      "y_coordinate": "A"  
    }
```

### AllotmentController
The method createAllotment() calls the createAllotment() method from the AllotmentService class. An Allotment allotment is passed in (allotment.getId() should be null). The method returns void. The methods requests the body as it is altering the database.
```
    @PostMapping
    public void createAllotment(@RequestBody Allotment allotment) {
        allotmentService.createAllotment(allotment);
    }
```

### AllotmentService
The method createAllotment() calls the createAllotment() method from the AllotmentDAO interface. An Allotment allotment is passed in (allotment.getId() should be null). The method returns void. There is currently no additional logic.
```
    public void createAllotment(Allotment allotment) {
        allotmentDAO.createAllotment(allotment);
    }
```

### AllotmentDAO
The interface method createAllotments() takes in no parameters and creates an Allotment in the SQL database. The only implementation is on the AllotmentDatabaseAccessService class.

```
    int createAllotment(Allotment allotment);
```

### AllotmentDatabaseAccessService
The method createAllotment() takes in an Allotment allotment (allotment.getId() should be null) and returns an Integer. The SQL query inserts the new allotment into the allotments table. The id is auto-generated and so is not passed in from the Allotment object.

```
    @Override
    public int createAllotment(Allotment allotment) {
        String sql = "insert into allotments (x_coordinate,y_coordinate) values (?,?);";
         return jdbcTemplate.update(sql, allotment.getX_coordinate(), allotment.getY_coordinate());

    }
```
