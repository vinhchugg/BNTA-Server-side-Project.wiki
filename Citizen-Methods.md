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


