# getAllCitizens()

## Description
This method returns a list of all the citizens in the SQL database. This is a GET method for the URL "/citizens"

## Input and Output
This method has no input.

Sample output: Status Code ___200___
```json
    [
      {
        "id": 6,
        "fullName": "Taddeo Fassbindler",
        "house_id": 4,
        "workplace_id": 1
      },
      {
        "id": 7,
        "fullName": "Hendrik Perryman",
        "house_id": 4,
        "workplace_id": 2
      }
    ]
```

## CitizenController
The method getAllCitizens() calls the ___getAllCitizens()___ method from the ___CitizenService___ class. No parameters are passed in. The method returns a list of Citizen objects. There is no additional logic.
```java
    @GetMapping
    public List<Citizen> getAllCitizens() {
        return citizenService.getAllCitizens();
    }
```
## CitizenService
The method getAllCitizens() calls the ___selectAllCitizens()___ method from the ___CitizenDAO___ interface. No parameters are passed in. The method returns a list of Citizen objects. There is no additional logic.
```java
    public List<Citizen> getAllCitizens() {
        return citizenDAO.selectAllCitizens();
    }
```

## CitizenDAO
The interface method selectAllCitizens() takes in no parameters and returns a list of Citizen objects. The only implementation is on the ___CitizenDatabaseAccessService___ class.
```java
    List<Citizen> selectAllCitizens();
```

## CitizenDatabaseAccessService
The method selectAllCitizens() takes in no parameters and returns a list of Citizen objects. The SQL query returns a table of all the entries from the ___citizens___ table. 
```java
    @Override
    public List<Citizen> selectAllCitizens() {
        String sql = """
                SELECT *
                FROM citizens;
                """;

        return jdbcTemplate.query(sql, rowMapper);
    }
```
The method uses a rowMapper. The rowMapper constructs a new Citizen object using each row of the SQL table.
```java
    RowMapper rowMapper = new RowMapper() {
        @Override
        public Object mapRow(ResultSet rs, int rowNum) throws SQLException {
            Citizen citizen = new Citizen(
                    rs.getInt("id"),
                    rs.getString("fullName"),
                    rs.getInt("house_id"),
                    rs.getInt("workplace_id"));
            return citizen;
        }
    };
```
---

# getCitizenById()

## Description
This method returns a citizen with a given ID from the SQL database. This is a GET method for the URL "citizens/{id}"

## Input and Output
This method has no input.

Sample output: Status code ___200___
```json
    {
      "id": 6,
      "fullName": "Taddeo Fassbindler",
      "house_id": 4,
      "workplace_id": 1
    }
```

## CitizenController
The method getCitizenById() calls the ___getCitizenById()___ method from the ___CitizenService___ class. The Integer id is passed in. The method returns a Citizen object as an optional. There is no additional logic.
```java
    @GetMapping("{id}")
    public Optional<Citizen> getCitizenById(@PathVariable("id") Integer id) {
        return citizenService.getCitizenById(id);
    }
```

## CitizenService
The method getCitizenById() calls the ___selectCitizenById()___ method from the ___CitizenDAO___ interface. The Integer id is passed in. The method returns a Citizen object as an Optional.

If the interface returns an empty Optional, the method throws a ___ResourcesNotFoundException___. This is a 404 error that says that there is no citizen in the database with the given ID.

```java
    public Optional<Citizen> getCitizenById(Integer id) {
        if (citizenDAO.selectCitizenById(id).isEmpty()) {
            throw new ResourcesNotFoundException("Citizen with id "+id+" does not exist");
        }
        return citizenDAO.selectCitizenById(id);
    }
```

## CitizenDAO
The interface method selectCitizenById() takes in an Integer id and returns a Citizen object as an Optional. The only implementation is on the ___CitizenDatabaseAccessService___ class.
```java
    Optional<Citizen> selectCitizenById(Integer id);
```

## CitizenDatabaseAccessService
The method selectCitizenById() takes in an Integer id and returns a Citizen object as an Optional. The SQL query returns all the rows for the entry with the given ID in the ___citizens___ table. The query finds the first entry with the given ID and returns it as an Optional.
```java
    @Override
    public Optional<Citizen> selectCitizenById(Integer id) {
        String sql = """
                SELECT *
                FROM citizens
                WHERE id = ?;
                """;

        return jdbcTemplate.query(sql, rowMapper, id)
                .stream()
                .findFirst();
    }
```
This method uses a rowMapper. The rowMapper constructs a new Citizen object using each row of the SQL table with the given ID.
```java
    RowMapper rowMapper = new RowMapper() {
        @Override
        public Object mapRow(ResultSet rs, int rowNum) throws SQLException {
            Citizen citizen = new Citizen(
                    rs.getInt("id"),
                    rs.getString("fullName"),
                    rs.getInt("house_id"),
                    rs.getInt("workplace_id"));
            return citizen;
        }
    };
```
---

# insertCitizen()

## Description
This method inserts a citizen into the SQL database. This is a POST method for the URL "/citizens"

## Input and Output
Sample input: When passing in a citizen, id should be null/not included as this property is not passed to the database. It is auto-generated by the database.
```json
    {
        "fullName": "David Ellmitch",
        "home_id": 2,
        "workplace_id": 3
    }
```

Sample output: Status code ___200___

## CitizenController
The method insertCitizen() calls the ___insertCitizen()___ method from the ___CitizenService___ class. A Citizen citizen is passed in (citizen.getId() should be null). The method returns void. The methods requests the body as it is altering the database.
```java
    @PostMapping
    public void insertCitizen(@RequestBody Citizen citizen) {
        citizenService.insertCitizen(citizen);
    }
```

## CitizenService
The method insertCitizen() calls the ___insertCitizen()___ method from the ___CitizenDAO___ interface. A Citizen citizen is passed in (citizen.getId() should be null). The method returns void. There is currently no additional logic.
```java
    public void insertCitizen(Citizen citizen) {
        citizenDAO.insertCitizen(citizen);
    }
```

## CitizenDAO
The interface method insertCitizen() takes in a Citizen citizen (citizen.getId() should be null) and returns an Integer. The only implementation is on the ___CitizenDatabaseAccessService___ class.
```java
    int insertCitizen(Citizen citizen);
```

## CitizenDatabaseAccessService
The method insertCitizen() takes in a Citizen citizen (citizen.getId() should be null) and returns an Integer. The SQL query inserts the citizen into the ___citizens___ table. The id is auto-generated and so is not passed in from the Citizen object.
```java
    @Override
    public int insertCitizen(Citizen citizen) {
        String sql = """
                INSERT INTO citizens (fullName, house_id, workplace_id)
                VALUES (?, ?, ?);
                """;
        return jdbcTemplate.update(
                sql,
                citizen.getFullName(),
                citizen.getHouse_id(),
                citizen.getWorkplace_id());
    }
```
---

# deleteCitizen()

## Description
This method deletes a citizen with a given ID from the SQL database. This is a DELETE method for the URL "/citizens/{id}"

## Input and Output
This method has no input

Sample output: Status code ___200___

## CitizenController
The method deleteCitizen() calls the ___deleteCitizen()___ method from the ___CitizenService___ class. An Integer id is passed in. The method returns void. The methods requests the body as it is altering the database.
java```
    @DeleteMapping("{id}")
    public void deleteCitizen(@PathVariable("id") @RequestBody Integer id) {
        citizenService.deleteCitizen(id);
    }
```

## CitizenService
The method deleteCitizen() calls the ___deleteCitizen()___ method from the ___CitizenDAO___ interface. An Integer id is passed in. The method returns void. 

The method calls ___getCitizenById()___ from the ___CitizenDAO___ interface to check if a citizen with the given id is the database. If the interface returns an empty Optional, the method throws a ___ResourcesNotFoundException___. This is a 404 error that says that there is no citizen in the database with the given ID.

```java
   public void deleteCitizen(Integer id) {
        if (citizenDAO.selectCitizenById(id).isEmpty()) {
            throw new ResourcesNotFoundException("Citizen with id " + id + " does not exist");
        }
        citizenDAO.deleteCitizen(id);
    }
```

## CitizenDAO
The interface method deleteCitizen() takes in an Integer id and returns an Integer. The only implementation is on the ___CitizenDatabaseAccessService___ class.
```java
    int deleteCitizen(int id);
```

## CitizenDatabaseAccessService
The method deleteCitizen() takes in an Integer id and returns an Integer. The SQL query deletes a citizen with the given id from the ___citizens___ table.
```java
    @Override
    public int deleteCitizen(int id) {
        String sql = """
                DELETE FROM citizens
                WHERE id = ?;
                """;
        return jdbcTemplate.update(sql, id);
    }
```
---

# updateCitizen()

## Description
This method updates a citizen with a given ID from the SQL database. This is a PUT method for the URL "/citizens/{id}"

## Input and Output
Sample input: When passing in a citizen, id should be null as this property is not passed to the database. The id for citizen is taken from the URL. This method updates all fields (other than id), so the fields not being updated must still be populated with the correct values.
```json
    {
        "fullName": "Steve Steverman",
        "home_id": 5,
        "workplace_id": 1
    }
```

Sample output: Status code ___200___


## CitizenController
The method updateCitizen() calls the ___updateCitizen()___ method from the ___CitizenService___ class. An Integer id and a Citizen citizen is passed in (citizen.getId() should be null). The method returns void. The methods requests the body as it is altering the database.
```java
    @PutMapping("{id}")
    public void updateCitizen(@PathVariable("id") Integer id, @RequestBody Citizen citizen) {
        citizenService.updateCitizen(id, citizen);
    }
```

## CitizenService
The method updateCitizen() calls the ___updateCitizen()___ method from the ___CitizenDAO___ interface. An Integer id and a Citizen citizen is passed in (citizen.getId() should be null). The method returns void.

The method calls ___getCitizenById()___ from the ___CitizenDAO___ interface to check if a citizen with the given id is the database. If the interface returns an empty Optional, the method throws a ___ResourcesNotFoundException___. This is a 404 error that says that there is no citizen in the database with the given ID.

Next, the method checks if the citizen that exists in the database has the same values in each property field as the citizen that is passed into the method. If the two citizens are the same, the method throws a ___NotModifiedException___. This is a 304 error that says that there is no change in the citizen being updated.

```java
    public void updateCitizen(Integer id, Citizen citizen) {
        if (citizenDAO.selectCitizenById(id).isEmpty()) {
            throw new ResourcesNotFoundException("Citizen with id " + id + "does not exist");
        }
        if (citizenDAO.selectCitizenById(id).equals(Optional.of(citizen))) {
            throw new NotModifiedException("No modifications made to citizen with id " + id);
        }
        citizenDAO.updateCitizen(id, citizen);
    }
```

## CitizenDAO
The interface method updateCitizen() takes in an Integer id and a Citizen citizen (citizen.getId() should be null) and returns an Integer. The only implementation is on the ___CitizenDatabaseAccessService___ class.
```java
    int updateCitizen(Integer id, Citizen citizen);
```

## CitizenDatabaseAccessService
The method updateCitizen() takes in an Integer id and a Citizen citizen (citizen.getId() should be null) and returns an Integer. The SQL query inserts the property values of the citizen being passed in into citizen with the same if in the ___citizens___ table. The id is not passed in as the id is constant.
```java
    @Override
    public int updateCitizen(Integer id, Citizen citizen) {
        String sql = """
                UPDATE citizens 
                SET fullName = ?, house_id = ?, workplace_id = ?
                WHERE id = ?;
                """;
        return jdbcTemplate.update(
                sql,
                citizen.getFullName(),
                citizen.getHouse_id(),
                citizen.getWorkplace_id(),
                id);
    }
```
---