# Working With Entities #

## Organizing and naming entities ##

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


## Annotating fields ##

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

The `SpaceCharge` embeddable class

```java
package gr.hcaa.avis.core.domain.rents;

import java.math.BigDecimal;

import javax.persistence.Embeddable;
import javax.persistence.JoinColumn;
import javax.persistence.ManyToOne;
import javax.validation.constraints.NotNull;

@Embeddable
public class SpaceCharge {
    @ManyToOne
    @JoinColumn(name="SPACE_ID")
    private Space space;

    @NotNull
    private BigDecimal contractCharge;

    public Space getSpace() {
        return space;
    }
    public void setSpace(Space space) {
        this.space = space;
    }
    public BigDecimal getContractCharge() {
        return contractCharge;
    }
    public void setContractCharge(BigDecimal contractCharge) {
        this.contractCharge = contractCharge;
    }
}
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
