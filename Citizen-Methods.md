# getAllCitizens()

## Description
This method returns a list of all the citizens in the SQL database. This is a Get method for the URL "/citizens"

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

# getCitizenById()

## Description
This method returns a citizen with a given ID from the SQL database. This is a Get method for the URL "citizens/{id}"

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
    public void deleteCitizen(Integer id) {
        if (citizenDAO.selectCitizenById(id).isEmpty()) {
            throw new ResourcesNotFoundException("Citizen with id " + id + " does not exist");
        }
        citizenDAO.deleteCitizen(id);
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