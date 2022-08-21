This is a list of all of the functions in the code used in AC. This is a WIP list.

### computeStandardPrice

Computes standard/default price of a route when given a Link class object and the flight class (Y/J/F)

## Parameters
### computeStandardPrice(link, linkClass)
* link 

Type: ``Link`` 

A Link class object. The formula uses distance and flight type defined in it.

* LinkClass

Type: ``LinkClass``

The class of pax to use for calculation. Possible values: "ECONOMY", "BUSINESS", "FIRST".

### computeStandardPrice(distance, flightType, linkClass)
* distance

Type: ``int`` 

The distance of the route in kilometers.

* flightType

Type: ``FlightType``

The type of flight, whether it is a short haul, medium haul or long haul, and whether it is a domestic, international or intercontinental flight. 

* linkClass

Type: ``linkClass``

The class of pax to use for calculation. Possible values: "ECONOMY", "BUSINESS", "FIRST".

## Output

Type: ``int``

Default/standard price of the route. 

## Files
### Defined in
[Pricing.scala](https://github.com/patsonluk/airline/blob/master/airline-data/src/main/scala/com/patson/model/Pricing.scala#L17)
### Used in

* [AirlineGenerator.scala](https://github.com/patsonluk/airline/blob/master/airline-data/src/main/scala/com/patson/init/AirlineGenerator.scala#L142)

* [AirportSimulation.scala](https://github.com/patsonluk/airline/blob/master/airline-data/src/main/scala/com/patson/AirportSimulation.scala#L223)

* [AirportSimulationSpec.scala](https://github.com/patsonluk/airline/blob/master/airline-data/src/test/scala/com/patson/AirportSimulationSpec.scala#L76)

* [GenericTransit.scala](https://github.com/patsonluk/airline/blob/master/airline-data/src/main/scala/com/patson/model/GenericTransit.scala#L13)

* [LinkApplication.scala (airline-web)](https://github.com/patsonluk/airline/blob/master/airline-web/app/controllers/LinkApplication.scala#L715)

* [LinkApplication.scala (airline-rest)](https://github.com/patsonluk/airline/blob/master/airline-rest/app/controllers/LinkApplication.scala#L362)

* [LinkSimulationSpec.scala](https://github.com/patsonluk/airline/blob/master/airline-data/src/test/scala/com/patson/LinkSimulationSpec.scala#L59)

* [PassengerSimulation.scala](https://github.com/patsonluk/airline/blob/master/airline-data/src/main/scala/com/patson/PassengerSimulation.scala#L293)

* [Transport.scala](https://github.com/patsonluk/airline/blob/master/airline-data/src/main/scala/com/patson/model/Transport.scala#L60)
