# Create a business entity #

References:

* [Java tutorial - Persistence - Entities](https://docs.oracle.com/javaee/7/tutorial/persistence-intro001.htm#BNBQA)
* [Java naming conventions](http://www.oracle.com/technetwork/java/codeconventions-135099.html)
* [Domain Driven Design](http://en.wikipedia.org/wiki/Domain-driven_design)

## Create the Java class ##

### Organizing and naming entities ###

Create java packages to accommodate related artifacts (entity classes, repositories, services etc). A way to do this could be creating different packages per domain module e.g. gr.mycompany.myproduct.code.domain.accounting.
Also, according to Domain Driven Design, classes should be organized in contextual groups. See a typical example:

```
gr
 +- mycompany
    +- myproduct
       +- core
       |   +- domain
       |   |   +- base
       |   |   |  +- TimePeriod.java
       |   |   |  +- Address.java
       |   |   |
       |   |   +- accounting
       |   |       +- Customer.java
       |   |       +- Invoice.java
       |   |
       |   +- repository
       |   |   +- base
       |   |   |  +- TimePeriodsRepository.java
       |   |   |  +- AddressesRepository.java
       |   |   |
       |   |   +- accounting
       |   |       +- CustomersRepository.java
       |   |       +- InvoicesRepository.java
       |   |
       |   +- service
       |       +- accounting
       |           +- BillingService.java
       |
       +- persistence.jpa
       |   +- accounting
       |       +- JpaCustomersCustomRepository.java
       |
       +- web
       |   +- controller
       |       +- accounting
       |           +- CustomerController.java
       |
       +- support
          +- DateUtil.java
```

Name the entities, the respective java file and the entity fields using singular e.g. Customer. Use plural to name the database table e.g. CUSTOMERS

### Sample class

Copy the sample code in the correct package (according to the proposed structure above) and make the required changes.

Remove the QAircraft class if created in `target/generated-sources/java`

```java
package gr.hcaa.avis.core.domain;

import gr.com.ist.commun.core.domain.security.EntityBase;

import javax.persistence.Column;
import javax.persistence.Entity;
import javax.persistence.JoinColumn;
import javax.persistence.ManyToOne;
import javax.persistence.Table;
import javax.validation.constraints.NotNull;
import javax.validation.constraints.Pattern;

import org.hibernate.envers.Audited;

@Entity
@Table(name="AIRCRAFTS")
@Audited
public class Aircraft extends EntityBase {
    @Column(unique = true, length=10)
    @NotNull
    @Pattern(regexp="^[A-Z0-9]+$")
    private String registration;

    @JoinColumn(name="AIRCRAFT_TYPE_ID")
    @ManyToOne()
    private AircraftType aircraftType;

    @JoinColumn(name="AIRLINE_ID")
    @ManyToOne(optional=true)
    private Airline airline;

    private Integer mtowInKilosOverride;

    private Integer passengerSeatsOverride;

    private String airlineLegacyCode; // FIXME move this out of this entity

    public String getRegistration() {
        return registration;
    }

    public void setRegistration(String registration) {
        this.registration = registration;
    }

    public AircraftType getAircraftType() {
        return aircraftType;
    }

    public void setAircraftType(AircraftType aircraftType) {
        this.aircraftType = aircraftType;
    }

    public Airline getAirline() {
        return airline;
    }

    public void setAirline(Airline airline) {
        this.airline = airline;
    }

    public Integer getMtowInKilosOverride() {
        return mtowInKilosOverride;
    }

    public void setMtowInKilosOverride(Integer mtowInKilosOverride) {
        this.mtowInKilosOverride = mtowInKilosOverride;
    }
    
    public Integer getPassengerSeatsOverride() {
        return passengerSeatsOverride;
    }

    public void setPassengerSeatsOverride(Integer passengerSeatsOverride) {
        this.passengerSeatsOverride = passengerSeatsOverride;
    }

    public String getAirlineLegacyCode() {
        return airlineLegacyCode;
    }

    public void setAirlineLegacyCode(String airlineLegacyCode) {
        this.airlineLegacyCode = airlineLegacyCode;
    }

}

```

### Sample repository

Copy the sample code in the correct package (e.g. gr.mycompany.myproduct.core.repository.accounting) and make the required changes. 

```java
package gr.hcaa.avis.core.repository;

import gr.com.ist.commun.core.repository.SearchableByTerm;
import gr.com.ist.commun.persistence.jpa.AppRepository;
import gr.hcaa.avis.core.domain.Aircraft;

import java.util.UUID;

import org.springframework.data.repository.query.Param;

public interface AircraftsRepository extends AppRepository<Aircraft, UUID, Long>, SearchableByTerm<Aircraft> {

    Aircraft findByRegistration(@Param("registration") String value);

}
```
### Sample implementation of custom repository

If you want to add quick search functionality, you have to implement the `SearchableByTerm` interface. See sample code below and create a similar class under e.g. gr.mycompany.myproduct.persistence.jpa.accounting

```java
package gr.hcaa.avis.persistence.jpa;

import gr.com.ist.commun.core.repository.SearchableByTerm;
import gr.hcaa.avis.core.domain.Aircraft;
import gr.hcaa.avis.core.domain.QAircraft;
import gr.hcaa.avis.core.repository.AircraftsRepository;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.stereotype.Component;

import com.mysema.query.types.expr.BooleanExpression;

@Component("aircraftsRepositoryImpl")
public class JpaAircraftsCustomRepository implements SearchableByTerm<Aircraft> {
    @Autowired
    AircraftsRepository aircraftsRepository;

    @Override
    public Page<Aircraft> searchTerm(String term, Pageable pageable) {
        QAircraft aircraft = QAircraft.aircraft;
        BooleanExpression predicate;
        if (term == null) {
            predicate = null;
        } else if (term.matches("^#[A-Z0-9%_]+$")) {
            predicate = aircraft.registration.like(term.substring(1));
        } else if (term.matches("^[A-Z0-9]{3,5}$") && (!term.matches("^[0-9]+$"))) {
            predicate = aircraft.aircraftType.codeICAO.equalsIgnoreCase(term)
                    .or(aircraft.registration.containsIgnoreCase(term));
            if (term.matches("^[A-Z0-9]{3}$")) {
                predicate = predicate.or(aircraft.aircraftType.codeIATA.equalsIgnoreCase(term))
                		.or(aircraft.airline.codeICAO.containsIgnoreCase(term));
            }
        } else {
        	predicate = aircraft.registration.containsIgnoreCase(term)
        			.or(aircraft.airlineLegacyCode.containsIgnoreCase(term))
        			.or(aircraft.aircraftType.codeIATA.containsIgnoreCase(term))
		            .or(aircraft.aircraftType.codeICAO.containsIgnoreCase(term))
		            .or(aircraft.aircraftType.name.containsIgnoreCase(term))
		            .or(aircraft.airline.codeIATA.containsIgnoreCase(term))
                    .or(aircraft.airline.codeICAO.containsIgnoreCase(term))
                    .or(aircraft.airline.legacy2Char.containsIgnoreCase(term))
                    .or(aircraft.airline.legacy3Char.containsIgnoreCase(term))
                    .or(aircraft.airline.name.containsIgnoreCase(term));
            if (term.matches("^[0-9]+$")) {
            	predicate = predicate
            			.or(aircraft.mtowInKilosOverride.eq(new Integer(term)))
            			.or(aircraft.passengerSeatsOverride.eq(new Integer(term)))
            			.or(aircraft.aircraftType.mtowInKilos.eq(new Integer(term)))
            			.or(aircraft.aircraftType.passengerSeats.eq(new Integer(term)));
            }

        }

        return aircraftsRepository.findAll(predicate, pageable);
    }

}

```

## Create the UI for managing the entity

### Setup the "EntityDefinition" ###

Create a new javascript file under `webui/app/modules/accounting` with name e.g. `accounting.js`, copy the sample code below and make the required modifications.

```javascript
/*global define */
define(['jquery',
        'angular',
        'entityCrud/entityCrud',
        'angular-route',
        'core'
        ], function($, angular, entityCrud) {
	'use strict';

	var module = angular.module('accounting', ['ngRoute', '$strap', 'core']);

  module.factory('SpaceDefinition', ['SpaceAPI', 'SpaceTypeDefinition', 'AirportDefinition',
    function(SpaceAPI, SpaceTypeDefinition, AirportDefinition) {
      return {
        domainClassName: 'gr.hcaa.avis.core.domain.rents.Space',
        url: 'spaces',
        resourceApi: SpaceAPI,
        entityDisplayName: function(space) {
          return space.code + '@' + (space.airport || {}).codeIATA + '/' + (space.spaceType || {}).name;
        },
        name: {
          singular: 'Χώρος',
          singularGeneral: 'χώρου',
          plural: 'Χώροι',
          pluralGeneral: 'χώρων',
          singularAccusative: 'Χώρο',
          pluralAccusative: 'Χώρους'
        },
        fields: [
          {name: 'code', label: 'Κωδικός', length: 6, width: 1},
          {name: 'airport', label: 'Αεροδρόμιο', width: 2, selectFrom: AirportDefinition, selectFromFinder: 'findReportingAirports'},
          {name: 'spaceType', label: 'Τύπος Χώρου', width: 1, selectFrom: SpaceTypeDefinition},
          {name: 'areaInSquareMeters', label: 'Τετραγωνικά', width: 1, type: {numeric: 'MONETARY_AMOUNT'}},
          {name: 'chargePerSquareMeter', label: 'Χρέωση ανά Τετραγωνικό', width: 1, type: {numeric: 'MONETARY_AMOUNT'}}
        ]
      };
    }]);

  ['Space'].forEach(function(entity) {
    entityCrud.declareAngularStructuresForEntity(module, entity.entityName ? entity.entityName : entity, entity.options);
  });

  return module;
});
```

### Add an entry in the menu ###

1. Update the application menu variable in the `modules/webui/app/app.js`

```javascript
    var mainMenu = [
      {itemName: 'Λογιστική', implemented: true, subMenu: [
        {itemName: 'Πελάτες', location: 'customers', implemented: true},
      ]},
    ...
```

2. Add a dependency to the new javascript

```javascript
/*global define*/
define(['angular',
        'text!./app.html',
        'css!bootstrap-css',
        'css!styles/main',
        'css!font-awesome-css',
        'css!de-metr/style-metronic-minimized',
        'css!de-metr/style-minimized',
        'css!de-metr/default-minimized',
        'css!styles/library-style-overrides',
        'angular-route',
        'security/security',
        'home/home',
        'rlslog/rlslog',
        'help/help',
        'accounting/accounting',   // No .js suffix needed
        'support/logs/logs',
        'angular-blocks'], function (angular, appTemplate) {
	
	'use strict';

  var module = angular.module('app', ['ngRoute', /*'$strap', */'angular-blocks', 'security', 'home', 'rlslog', 'help', 'accounting', 'logs']);
```


### Annotating fields ###

Examples:

* [Java tutorial - Persistence - The order Application example](https://docs.oracle.com/javaee/7/tutorial/persistence-basicexamples001.htm#GIQST)
* AVIS - `Airport.java` contains examples on:
    * Field validations e.g. `@Column(unique=false, length=100, nullable=false)`
    * Enumerations
    * Associations to other entities

### Create field for association to other business entities ###

Example from AVIS `Airport` entity. Field country is a “many to one” association to the `Country` entity:

```java
    @ManyToOne(optional = false)
    @JoinColumn(name="COUNTRY_ID")
    private Country country;
```

### Create field for Many-To-Many association

Use for associations with many-to-many multiplicity. In the following example (User entity, roles field), a user has many roles and each role can be associated with many users.

```java

    @ManyToMany(fetch = FetchType.EAGER)
    @JoinTable(name = "USER_ROLE_GROUPS",
        joinColumns = @JoinColumn(name = "USER_ID", referencedColumnName = "ID"), 
        inverseJoinColumns = @JoinColumn(name = "ROLE_GROUP_ID", referencedColumnName = "ID"))

    private Set<RoleGroup> roles = new HashSet<RoleGroup>();

```

### Create field for "collection" ###

Defines a collection of instances of a basic type or embeddable class.

Example from AVIS `RentalContract` entity. The `rentedSpaces` field is used to persist a `SpaceCharge` Collection that holds the charging information of the `RentalContract`. The `SpaceCharge` is an **@Embeddable** with two fields, an association to the `Space` entity and an amount.

```java

    @ElementCollection(fetch=FetchType.EAGER)
    @CollectionTable(
            name="RENTAL_CONTRACT_SPACES",
            joinColumns = @JoinColumn(
name = "RENTAL_CONTRACT_ID", referencedColumnName = "ID"),
            uniqueConstraints = @UniqueConstraint(
columnNames={"RENTAL_CONTRACT_ID", "SPACE_ID"}))
    @OrderColumn
    private List<SpaceCharge> rentedSpaces = new ArrayList<SpaceCharge>();

```

### Create field for enumerated values (predefined list of values) ###

Example from `Airport` entity (see also `Continent.java`):

```java
    @Column(length = 2)
    @Type(type = "gr.com.ist.commun.core.domain.GenericEnumUserType")
    private Continent continent;
```

### Create “formula” fields ###

This is a way to get the result of a database expression as an entity field.

Example from `AircraftMovement` entity:


```java
    private static final String PAX_CARRIED_DB_EXPRESSION = "NVL(TOTAL_PAX,0) + NVL(TOTAL_PAX_INFANTS,0) + NVL(TRANSFER_PASSENGERS,0)";

    @Formula(PAX_CARRIED_DB_EXPRESSION)
    @NotAudited
    @JsonProperty
    private Integer paxCarried;
    public Integer getPaxCarried() {
        return zin(this.getTotals().getPax()) + zin(this.getTotals().getPaxInfants()) + zin(this.getTransferPassengers());
    }
```
> Best practice: Use constants instead of hardcoding database object names i.e. the expression in the above example should be like:
> "NVL("+TOTAL_PAX+",0) + NVL("+TOTAL_PAX_INFANTS+",0) + NVL("+TRANSFER_PASSENGERS+",0)". 
> The same constants should be used for annotating the respective entity fields.



## Writing a database update script ##

References:

* [http://www.liquibase.org/documentation/index.html](http://www.liquibase.org/documentation/index.html)
* [Liquibase datatypes and how they are converted for different databases](http://stackoverflow.com/a/28626825)

When a developer makes a change that affects one or more database objects, the liquibase changelog should be edited.
Add the changeSets in folder `src/main/liquibase-resources/gr/<mycompany>/<myproduct>/db.changelog-1.0.xml` 
(make sure that you update the correct changelog i.e. the one with the version number not yet released).

The generic liquibase datatypes should be used [see ref. #2](http://stackoverflow.com/a/28626825). They will be automatically translated appropriately for each DBMS.

Example of creating change sets for `Airline` entity:

```xml

    <changeSet author="ant (generated)" id="4">
        <createTable tableName="AIRLINES">
            <column name="ID" type="${type.uuid}">
                <constraints nullable="false"/>
            </column>
            <column name="VERSION" type="int"/>
            <column name="CODE_IATA" type="varchar(3)"/>
            <column name="CODE_ICAO" type="varchar(3)"/>
            <column name="LEGACY2CHAR" type="varchar(2)"/>
            <column name="LEGACY3CHAR" type="varchar(3)"/>
            <column name="LEGACY_SCHEDULED" type="boolean"/>
            <column name="NAME" type="varchar(50)"/>

            <column name="CREATED_ON" type="datetime"/>
            <column name="CREATED_BY_USER_ID" type="${type.uuid}"/>
            <column name="LAST_MODIFIED_ON" type="datetime"/>
            <column name="LAST_MODIFIED_BY_USER_ID" type="${type.uuid}"/>

        </createTable>
    </changeSet>

    <changeSet author="ant (generated)" id="14">
        <addPrimaryKey columnNames="ID" constraintName="SYS_C0058199" tableName="AIRLINES"/>
    </changeSet>

    <changeSet author="ant (generated)" id="33">
        <createIndex indexName="SYS_C0058200" tableName="AIRLINES" unique="true">
            <column name="CODE_ICAO"/>
        </createIndex>
    </changeSet>

    <changeSet id="20140319-4" author="lefteris">
        <comment>Add unique constraints in airlines</comment>
        <addUniqueConstraint tableName="AIRLINES" columnNames="CODE_ICAO" 
            constraintName="UC_AIRLINES_CODEICAO"/>
    </changeSet>

```

And because the entity is @Audited we also need:

```xml
    <changeSet author="zkeramidas (generated)" id="1397467790536-5">
        <createTable tableName="AIRLINES_AUD">
            <column name="ID" type="${type.uuid}">
                <constraints nullable="false"/>
            </column>
            <column name="REV" type="int">
                <constraints nullable="false"/>
            </column>
            <column name="REVTYPE" type="tinyint"/>
            <column name="CODE_IATA" type="varchar(3)"/>
            <column name="CODE_ICAO" type="varchar(3)"/>
            <column name="LEGACY2CHAR" type="varchar(2)"/>
            <column name="LEGACY3CHAR" type="varchar(3)"/>
            <column name="LEGACY_SCHEDULED" type="boolean"/>
            <column name="NAME" type="varchar(50)"/>
        </createTable>
    </changeSet>

    <changeSet author="zkeramidas (generated)" id="1397467790536-57">
        <addPrimaryKey columnNames="ID, REV" 
            constraintName="SYS_C00106870" tableName="AIRLINES_AUD"/>
    </changeSet>

    <changeSet author="zkeramidas (generated)" id="1397467790536-118">
        <addForeignKeyConstraint baseColumnNames="REV" baseTableName="AIRLINES_AUD"
            constraintName="FK_HQXRE04GGJQAB8Y52CO2WN4MT" deferrable="false" 
            initiallyDeferred="false" onDelete="RESTRICT" onUpdate="RESTRICT" 
            referencedColumnNames="ID" referencedTableName="REVISIONS"/>
    </changeSet>

    <changeSet author="tester" id="007">
        <addForeignKeyConstraint baseColumnNames="CREATED_BY_USER_ID" baseTableName="AIRLINES" constraintName="FK_AIRLINES_CREATED_BY_USER" deferrable="false" initiallyDeferred="false" onDelete="RESTRICT" onUpdate="RESTRICT" referencedColumnNames="ID" referencedTableName="USERS"/>
    </changeSet>
    <changeSet author="tester" id="008">
        <addForeignKeyConstraint baseColumnNames="LAST_MODIFIED_BY_USER_ID" baseTableName="AIRLINES" constraintName="FK_AIRLINES_LAST_USER" deferrable="false" initiallyDeferred="false" onDelete="RESTRICT" onUpdate="RESTRICT" referencedColumnNames="ID" referencedTableName="USERS"/>
    </changeSet>

```

### Extra configuration required for UUID

Note that in the above examples, `${type.uuid}` is used instead of `uuid`.

In the `master.xml` changelog of your application, you **have to add** the following mapping properties:

```xml
    <property name="type.uuid" value="bytea" dbms="postgresql"/>
    <property name="type.uuid" value="binary(16)" dbms="hsqldb"/>
    <property name="type.uuid" value="uuid" />
```

This fixes the incorrect mapping done by liquibase for PostgreSQL. Without the above properties,
liquibase sets the data type to `uuid` which is incompatible with the type expected by hibernate (which is `bytea`).


### Changes / refactorings involving database modifications

* If an initial changelog does not exist (i.e. a changelog file does not exist in `src/main/resources/liquibase`), generate it using the command:

    ```
    mvn liquibase:generateChangeLog -Ddatabase.driverClassName=oracle.jdbc.OracleDriver -Ddatabase.url=jdbc:oracle:thin:@192.168.60.23:1521:ORA10 -Ddatabase.username=... -Ddatabase.password=...
    ```

    and then remove the `-SNAPSHOT` string from the output file name.

    for complete usage instructions see: <http://www.liquibase.org/documentation/maven/maven_generateChangeLog.html>
 
* Using one of the database refactoring patterns described in <http://www.agiledata.org/essays/databaseRefactoringCatalog.html>, create a new local changeSet containing the database change in `src/main/resources/liquibase/db.changelog-${version}.xml` where `${version}` is the project version without the snapshot suffix.

    e.g. if `avis-webapp` current version is `1.3-SNAPSHOT` then you must put `1.3`

    Note: For instructions on changeSet syntax see <http://www.liquibase.org/documentation/changeset.html>

    WARNING: !!! DO NOT MODIFY ANY CHANGESETS THAT HAVE BEEN ALREADY RELEASED TO DATABASE ENVIRONMENTS OTHER THAN DEVELOPMENT (staging, production, etc)
     
* Using maven, run Liquibase to execute the new changeSet:

    ```
    mvn liquibase:update -Dliquibase.contexts=test -Ddatabase.driverClassName=oracle.jdbc.OracleDriver -Ddatabase.url=jdbc:oracle:thin:@192.168.60.23:1521:ORA10 -Ddatabase.username=DEV_AVIS_... -Ddatabase.password=DEV_AVIS_...
    ```

    Note: You should replace the host, port, user name and password in the command shown above with appropriate values. If you do not know these contact your team leader.

* Perform the corresponding changes in the application code (e.g., Java code)

* Test the new application code together with the database change

    ```
    mvn -Pliquibase -Dliquibase.contexts=test -Dspring.profiles.active="oracle,basic-auth" -Xmx1024m -Xss512k -XX:MaxPermSize=256m -Ddatabase.username=DEV_AVIS_... -Ddatabase.password=DEV_AVIS_... -Ddatabase.url=jdbc:oracle:thin:@192.168.60.23:1521:ORA10 -Ddatabase.driverClassName=oracle.jdbc.OracleDriver
    ```

    Note: You should replace the host, port, user name and password in the command shown above with appropriate values. If you do not know these contact your team leader.
    
* Commit both the changeSet and the application code.

### Liquibase database diff

    In order to perform diff on two databases and generate a changelog which will contain the changes that must be applied, run the following command (Oracle db example):
    
    ```
    mvn liquibase:diff -Ddatabase.driverClassName=oracle.jdbc.OracleDriver -Ddatabase.url=jdbc:oracle:thin:@192.168.60.23:1521:ORA10 
    -Ddatabase.username=... -Ddatabase.password=... -Dliquibase.referenceUrl=jdbc:oracle:thin:@192.168.60.23:1521:ORA10 
    -Dliquibase.referenceDriver=oracle.jdbc.OracleDriver -Dliquibase.referenceUsername=... -Dliquibase.referencePassword=... 
    -Dliquibase.diffChangeLogFile=/path/to/diffChangelog.xml
    ```
    
    Note that database.* properties refer to the base database (the one on which the changes will be applied) and liquibase.reference* properties to the target database.
    In the current setup CI_AVIS schema will be the base database and DEV_AVIS_* will be the target.
    -- WARNING: Always review the generated changelog for consistent changesets (ex. If the changelog contains a changeset which adds an already existing constraint it must be removed)
       and make sure that the changes described in the changelog are the ones we know that we made. 
    -- WARNING: Changesets that contain DROP tables, DROP columns e.t.c should not be applied at once and instead the migration procedure should be followed. (see Database refactoring with transition period paragraph).
       Changes which contain column size modifications (smaller size) should be inside a precondition that checks the max length of data in the column.
    

For more details see Liquibase documentation:
- <http://www.liquibase.org/bestpractices.html>
- <http://www.liquibase.org/documentation/maven/index.html>

   

## Adding validations ##

### Adding Validator class ###

Create a new class named like the entity class appending the “Validator” suffix. The class must implement org.springframework.validation.Validator interface and override the methods *supports* and *validate*. *supports* method associates the validator with the validated entity.

See for example: `AircraftMovementValidator` class

```java

@Component
public class AircraftMovementValidator implements Validator {
	@Override
	public boolean supports(Class<?> clazz) {
		return AircraftMovement.class.isAssignableFrom(clazz);
	}

	@Override
	public void validate(Object obj, Errors errors) {
	    QAircraftMovement amD = QAircraftMovement.aircraftMovement;
		Assert.notNull(obj);
```

### Populating validation errors ###
Use one of the *reject* or *rejectValue* methods to add a validation error in the Errors object.
See for example `AircraftMovementValidator` class


## Creating Repositories ##

References:

* [Defining repository interfaces](http://docs.spring.io/spring-data/jpa/docs/current/reference/html/#repositories.definition)
* [Query methods](http://docs.spring.io/spring-data/jpa/docs/current/reference/html/#repositories.query-methods)

See example: `CustomersRepository`

## Enable search (with search field) ##

Implement `SearchableByTerm` like in `JpaCustomersCustomRepository`

## Enable search (with criteria form) ##

See example:

* `AircraftMovementsController`
* `AircraftMovementsCustomRepository`
* `JpaAircraftMovementsCustomRepository`

----
Previous: [Create an application](Tutorial 01 - Create an application)
Next: [Add Business Logic](Tutorial 03 - Add Business Logic)