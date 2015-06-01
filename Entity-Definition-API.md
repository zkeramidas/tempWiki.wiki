# Create UI for managing an entity #

### Setup the "EntityDefinition" ###

Example of entity Airline in `webui/app/modules/flights/flightParameters.js`:

```javascript

  module.factory('AirlineDefinition', ['AirlineAPI', function(AirlineAPI) {
    return {
      domainClassName: 'gr.hcaa.avis.core.domain.Airline',
      url: 'airlines',
      resourceApi: AirlineAPI,
      name: {
        singular: 'Αεροπορική Εταιρία',
        singularGeneral: 'αεροπορικής εταιρίας',
        plural: 'Αεροπορικές Εταιρίες',
        pluralGeneral: 'αεροπορικών εταιριών'
      },
      fields: [
        {name: 'name', label: 'Όνομα Αεροπορικής Εταιρίας', length: 100, width: 3},
        {name: 'codeIATA', label: 'Κωδ. IATA', length: 3, width: 1, pattern: '/^[A-Z0-9]{2}[0-9]?$/', optional: true},
        {name: 'codeICAO', label: 'Κωδ. ICAO', length: 3, width: 1, pattern: '/^[A-Z0-9]{3}$/'}
      ]
    };
  }]);
```


### Setup "detail" list ###
Example of entity RentalContract in `webui/app/modules/rents/rents.js`. How to define `rentedSpaces` field to show as a detail list:

```javascript

        fields: [
          {name: 'rentedSpaces', label: 'Χώροι', showInList: false, multiValue: true, embedded: [
            {name: 'space', label: 'Χώρος', width: 6, selectFrom: SpaceDefinition},
            {name: 'contractCharge', label: 'Μηνιαία Χρέωση', width: 3, info: 'Σε περίπτωση σύμβασης αορίστου χρόνου θα πρέπει να περιλαμβάνει ΟΓΑ και χαρτόσημο.',
              type: {numeric: 'MONETARY_AMOUNT'}}
          ]},

```

### Update the application menu ###
Update the mainMenu object in `webui/app/modules/app.js`. Only 2 levels of submenus are supported currently.

The mainMenu object also holds security information. Set the accessRole attribute to control which roles have access to each menu option. For example:

```javascript

        {itemName: 'Οφειλές', location: 'customerDebts', accessRole: ['customerLedgerDebits_viewer']},

```

## The entity definition API ##

The entity definition is an javascript object that:

* Describes how to construct a UI for the entity (list and form display options, field visibility, field validations, etc)
* Describes field references (foreign key fields)
* Describes embedded collections
* Holds settings for invoking the REST API for the entity
* Defines formula fields
* Defines additional actions
* Defines code to execute upon specific events
* Defines *advanced search* options

### Options of the entity definition object

The entity definition is a javascript object. See the comments in the sample code that describe the usage of each property.

```javascript
    {
      readOnly: true                                                // Default is false. Setting it to true means that selecting a value in the list will not open a form for editing the entity. Also, an "+ Add" button will not be available for creating a new entry.
      domainClassName: 'gr.hcaa.avis.core.domain.Airport',          // The class name of the entity
      url: 'airports',                                              // For constructing the URL of the REST API
      resourceApi: AirportAPI,                                      // The resource API object. Framework automatically creates the standard API methods to create, update, delete and query the entity
      entityDisplayNameFields: ['codeIATA', 'codeHCAA', 'name'],    // The fields used in the entityDisplayName formula
      entityDisplayName: function(airport) {                        // The entity display name. Should be as short as possible and contain information to identify the entity. The resulting name is used in the selection lists of referencing entity fields
        return airport.codeIATA + ' ' + (airport.codeHCAA ? '(' + airport.codeHCAA + ') ' : '') + airport.name;
      },
      name: {                                                       // How to display the entity in Greek in various UI elements e.g. input field placeholders, form header
        singular: 'Αεροδρόμιο',
        singularGeneral: 'αεροδρομίου',
        singularAccusative: 'αεροδρόμιο',
        plural: 'Αεροδρόμια',
        pluralGeneral: 'αεροδρομίων'
      },
      fields: [                                                     // The entity field list. An array of field definitions. See next paragraph for the available options for each field
        { name: 'name', label: 'Όνομα Αεροδρομίου', length: 100, width: 3 },
        { name: 'legacyName', label: 'Συντομογραφία', length: 10, width: 2, optional: true},
        { name: 'codeIATA', label: 'Κωδ. IATA', length: 3, width: 1 },
        { name: 'codeICAO', label: 'Κωδ. ICAO', length: 4, width: 1, optional: true },
        { name: 'codeHCAA', label: 'Κωδ. ΥΠΑ', length: 5, width: 1, optional: true },
        { name: 'codeHCAALatin', label: 'Κωδ. ΥΠΑ (Λατ.)', length: 5, width: 1, optional: true},
        {name: 'country', label: 'Χώρα', width: 2, selectFrom: CountryDefinition}
      ],
      advancedSearch: {                                             // Setup and advanced search dialog for querying the entity using various criteria
        fields: [                                                   // An array of field definitions (see next paragraph). If a field definition exists in the fields array, there is no need to duplicate it here. Just enter the field name e.g. field 'legacyName' below
          {name: 'renter', label: 'Ενοικιαστής', selectFrom: CustomerDefinition},
          'legacyName',
          {name: 'adjustmentDateFrom', label: 'Ημερομηνία αναπροσαρμογής από', type: {dateTime: 'dd/mm/yyyy'}},
          {name: 'adjustmentDateTo', label: 'Ημερομηνία αναπροσαρμογής έως', type: {dateTime: 'dd/mm/yyyy'}}
        ],
        templateUrl: mySearchCriteriaTemplateUrl,                   // The template of a custom criteria dialog (html)
        apiAction: 'query',
        getDefaultCriteria: function() {}                           // Function to populate default criteria
        apiActionParams: function(criteria) {                       // Function that returns the parameters for the server request
          var params = {};
          angular.forEach(criteria, function(value, key) {
            if (criteria[key] && criteria[key].id) {
              params[key] = criteria[key].id;
            } else if (angular.isDate(value)) {
              params[key] = dateFilter(criteria[key], 'yyyy-MM-dd');
            } else if (params[key] !== '') {
              params[key] = criteria[key];
            }
          });
          return params;
        }
      },
      listView: {                                                   // Handle the list view
        dynamicColumnAttributes: function(apiRequestArguments) {    // Set dynamic attributes. In the example below, the "customer" field visibility depends on the "groupByCustomer" request argument.
          return {
            customer: {visible: apiRequestArguments.groupByCustomer}
          };
        },
        defaultActionUrl: function(
            entity, fieldDefinition, currentLocationSearch) {       // Add code for handling what is done when user clicks on the list elements
          return targetUrl + '?' + params;
        }
      },
      actions: [                                                    // An array of action objects that will be displayed on the top of the entity list view. See below for action objects definition
        {text: 'Άφιξη', color: 'green', iconleft: 'fa-plus', iconright: 'fa-plane fa-rotate-90', url: 'new?movementType=ARRIVAL', type: 'constructor'},
        {text: 'Αναχώρηση', color: 'green', iconleft: 'fa-plus', iconright: 'fa-plane', url: 'new?movementType=DEPARTURE', type: 'constructor'}
      ],
      events: {
        onPreCreate: function(entity) {                             // Function to call when creating a new entry. Useful for populating fields with default values.
            //
        },
        onPostUpdate: function(entity, callback) {                  // Function to call after updating entity
            //
        },
        onPostCreate: function(entity, entityId, successCallback) { // Function to call after creating entity
            //
        }
      },
    };
```

### Field definition options ###

Field definition is a javascript object with various properties. See table for details.

Property | Example Value | Description
-------- | ------------- | -----------
name | 'name' | The field name. Should match the entity field on server side
label | 'Όνομα' | The field label to use as the input label or column header
length | 50 | The maximum length of characters allowed
width | 3 | The width of the column in the entity list. It is a ratio and it depends on the width of all the visible columns. e.g. if there are three columns visible on a list view and the respective widths are: 5.5, 2.5, 2 then the first column should have the 55% of the total width, the 2nd should be 25% and the third 20% of the total width.
optional | true | If the field is mandatory or not
pattern | "regexp" | A regular expression for validating input e.g enter the pattern '/^[0-9]{1,4}$/' for accepting a number one to four digits long.
patternMessage | 'Δεν είναι σύμφωνο με...' | The message to display when the entered value does not match the pattern
type | {"typeName": "displayFormat"} | The field type (if not simple type i.e. string, int). Examples: 'boolean', {numeric: "numericPattern"}, {dateTime: 'dd/MM/yyyy'}, type: {dateRange: {format: 'dd/MM/yyyy'}}. "numericPattern" can be one of: TWO_DECIMALS_NUMBER, SIX_DECIMALS_NUMBER, MONETARY_AMOUNT, MONETARY_AMOUNT_4DECS, NON_NEGATIVE_INTEGER, NATURAL_NUMBER
info | 'Προσέξτε το εξής: ...' | A help text. Shows up as a (i) icon beside the field. User hovers on the icon to display a tooltip with this text
showInList | false | If the field should show up in the list view. Default is TRUE. Set to 'optional' to not display initially but allow the user to show it if needed.
embedded | [fieldDef1, fieldDef2, ...], | Displays a detail list. An array of fieldDefinition objects. Field names should match the corresponding field's @ElementCollection on the server side entity class
selectFrom | "dataSource" | Use for selecting value(s) from a drop down select box. The "dataSource" can be another entityDefinition object (e.g. selectFrom: CountryDefinition) or an array of objects of the form: [{id: 'val1', text: 'επιλογή 1'}, {id: 'val2', text: 'επιλογή 2'}, ...]
multiValue | true | If field can hold more than one value i.e. it is a collection. Use in combination with "embedded? or "selectFrom" options
selectFromFinder | 'finder' | Use a custom finder name (there should be a corresponding controller and repository method on the server side) or function.
canBeSetWhen | "function" | If function returns true, field is editable. Function could for example consider other field values for calculating the result.
displayAs | "function" | Function that handles how the field value is displayed on the entity list. Useful in cases of "multiValue" fields that we want to display a preview (or all) of the contents on the entity list view.

### Action definition options ###

Reference: [Font Awesome Icons](http://fortawesome.github.io/Font-Awesome/icons/)

```javascript
      {
        text: 'Άφιξη',                              // The text to display on the button
        color: 'green',                             // The css class of the color of the button.
        iconleft: 'fa-plus',                        // Optional. The css class of the font-awesome library for the icon to display on the left side of the button.
        iconright: 'fa-plane fa-rotate-90',         // Optional. The css class of the font-awesome library for the icon to display on the right side of the button.
        url: 'new?movementType=ARRIVAL',            // The URL to append to the base url. Any parameters will be used as initial values if the option "type" is set to "constructor"
        type: 'constructor'                         // Looks for any url parameters and sets initial values on the entity model
      }
```


# Additional UI elements #

### Add "formula" fields ###

Use formula fields to show calculated information on the UI. Example from `webui/app/modules/flights/flightParameters.js`:

```javascript

      fields: [
        {name: 'registration', label: 'Αριθμός Νηολογίου', length: 10, pattern: '/^[A-Z0-9]+$/', width: 1},
        {name: 'airline', label: 'Αεροπορική Εταιρία', width: 2, selectFrom: AirlineDefinition, optional: true},
        {name: 'aircraftType', label: 'Τύπος Αεροσκάφους', width: 4, selectFrom: AircraftTypeDefinition},
        {
          label: 'Θέσεις / MTOW Τύπου',
          formulaFields: ['aircraftType'],
          formula: function(entity) {
            if (entity.aircraftType) {
              return (entity.aircraftType.passengerSeats ? entity.aircraftType.passengerSeats.toString() : '-') + ' / ' +
                  (entity.aircraftType.mtowInKilos ? entity.aircraftType.mtowInKilos.toString() : '-');
            }
          },
          width: 1
        },

```

### Create a criteria form (to enable search) ###

See example in `webui/app/modules/flights` on creating a criteria modal dialog. The steps to create a criteria dialog are:

* Create the dialog (see `aircraftMovementsCriteria.html`)
* Import the dialog as a template in the angular module. See snippet from `aircraftMovements.js`:

```javascript

/* globals define, $ */
define(['angular',
  'entityCrud/entityCrud',
  'text!./aircraftMovementForm.html',
  'text!./aircraftMovementsCriteria.html',
  './flightParameters',
  'angular-route',
  'angular-resource',
  'support/dialogs/dialogs',
  'support/support',
  'core'], function(angular, entityCrud, aircraftMovementFormTemplate, aircraftMovementCriteriaTemplate) {
  'use strict';

  var module = angular.module('aircraftMovements', ['ngResource', 'ngRoute', 'core', 'entityCrud', 'flightParameters', 'dialogs', 'support']);

  var aircraftMovementCriteriaTemplateUrl = 'flights/aircraftMovementsCriteria.html';

  module.run(['$templateCache', function($templateCache) {
    $templateCache.put('flights/aircraftMovementForm.html', aircraftMovementFormTemplate);
    $templateCache.put(aircraftMovementCriteriaTemplateUrl, aircraftMovementCriteriaTemplate);
  }]);
```

* Add the object **advancedSearch** in the entity definition of the related entity. See snippet from `aircraftMovements.js`:

```javascript

      advancedSearch: {
        fields: [
          {name: 'reportingAirport', label: 'Αεροδρόμιο', selectFrom: AirportDefinition, multiValue: true, selectFromFinder: 'findReportingAirports'},
          {name: 'movementDatetimeFrom', label: 'Ημερομηνία από', type: {dateTime: 'dd/mm/yyyy'}},
          {name: 'movementDatetimeTo', label: 'Ημερομηνία έως', type: {dateTime: 'dd/mm/yyyy'}},
          'sequenceNumber',
          'flightNumber',
          {name: 'airline', label: 'Εταιρεία', selectFrom: AirlineDefinition, multiValue: true},
          'movementType',
          {name: 'originOrDestinationAirport', label: 'Αεροδρόμιο αφετηρίας/προορισμού', selectFrom: AirportDefinition, multiValue: true},
          'flightType',
          {name: 'aircraft', label: 'Αεροσκάφος', selectFrom: AircraftDefinition, multiValue: true},
          {name: 'aircraftType', label: 'Τύπος Α/φ.', selectFrom: AircraftTypeDefinition, multiValue: true},
          {name: 'movementStatus', label: 'Κατάσταση Κίνησης', selectFrom: [{id: 'CONFLICTING', text: 'Αεροσκάφος σε 2 σημεία'}]}
        ],
        templateUrl: aircraftMovementCriteriaTemplateUrl,
        apiAction: 'complexSearch',
        getDefaultCriteria: function() {
          return {reportingAirport: preferredAirportService.getPreferredAirport()};
        }
      }
```

* Add the **complexSearch** api method in the resource api of the related entity. See snippet from `aircraftMovements.js`:

```javascript

  var aircraftMovementOptions = {
    formTemplate: aircraftMovementFormTemplate,
    resourceApi: {
      findPossibleSiblings: {
        method: 'GET',
        url: 'findPossibleSiblings',
        isArray: true
      },
      complexSearch: {
        method: 'GET',
        url: 'complexSearch'
      },
      findRelatedDeparture: {
        method:'GET',
        url:'search/findIdBySiblingAircraftMovementId'
      }
    }
  };

```


### Adding action buttons ###

* Example of adding action buttons for adding a new record supplying some initial values. Add **actions** array in the entity definition. See example in `aircraftMovements.js`:

```javascript

      actions: [
        {text: 'Άφιξη', color: 'green', iconleft: 'fa-plus', iconright: 'fa-plane fa-rotate-90', url: 'new?movementType=ARRIVAL', type: 'constructor'},
        {text: 'Αναχώρηση', color: 'green', iconleft: 'fa-plus', iconright: 'fa-plane', url: 'new?movementType=DEPARTURE', type: 'constructor'}
      ],
```

* Example of action button that invokes a service on the server. See example of an action running a report in `modules/billing/billing.js`:

```javascript

        actions: [
          {text: 'Ανάλυση Χρέωσης', color: 'yellow', iconleft: 'fa-external-link', url: getReportUrlFn, urlTarget: '_blank', type: 'instance', authority: {operation: 'view'}}
        ]
      };

```


