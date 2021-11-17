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
The interface method selectAllAllotments() takes in no parameters and returns a list of Allotment objects. The only implementation is on the CitizenDatabaseAccessService class.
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