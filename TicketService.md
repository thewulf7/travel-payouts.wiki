#TicketService

Documentation for TicketsService.

```php
$travel        = new thewulf7\travelPayouts\Travel('YOUR_TOKEN');
$ticketService = $travel->getTicketService();
```

###getLatestPrices

Flights found by our users in the last 48 hours

#####Method

```php
getLatestPrices($origin = '', $destination = '', $one_way = false, $currency = 'rub', $period_type = 'year',
$page = 1, $limit = 30, $show_to_affiliates = true, $sorting = 'price', $trip_class = TicketsService::ECONOMY_CLASS,
$trip_duration = 0)
```
#####Parameters
```php
@param string        $origin              City IATA code.
@param string        $destination         City IATA code.
@param boolean|false $one_way             One-way or round trip. Default value: false
@param string        $currency            Currency of prices. Default value is rub.
@param string        $period_type         Type of date period. 
                                          Possible values ['year', 'month', 'seasson', 'day']
@param int           $page                Number of the page. Default value: 1
@param int           $limit               Number or the results. Default value: 1
@param bool|true     $show_to_affiliates  false - all prices, true - prices found with affiliate marker
                                          (recommended). Default value is true.
@param string        $sorting             Sort by field. 
                                          Possible values ['price', 'route', 'distance_unit_price']
@param int           $trip_class          Class of trip. 
                                          Possible values [
                                                TicketsService::ECONOMY_CLASS,
                                                TicketsService::BUSINESS_CLASS,
                                                TicketsService::FIRST_CLASS
                                          ]
@param int           $trip_duration       Trip duration in days
```

#####Example
```php
$tickets = $ticketService->getLatestPrices('LED', 'MOW', false, 'rub', 'year', 1, 10);
```

***

###getMonthMatrix

Prices for each day of the month, grouped by number of stops

#####Method

```php
getMonthMatrix($origin, $destination, $month, $currency = 'rub', $show_to_affiliates = true)
```

#####Parameters
```php
@param string    $origin              City IATA code.
@param string    $destination         City IATA code.
@param string    $month               First day of month in format "%Y-%m-01"
@param string    $currency            Currency of prices. Default value is rub.
@param bool|true $show_to_affiliates  false - all prices, true - prices found with affiliate marker
                                      (recommended). Default value is true.
```
#####Example

```php
$tickets = $ticketService->getMonthMatrix('LED', 'HKT', '2016-02-01');
```

***

###getNearestPlacesMatrix

Returns prices for cities closest to the ones specified.

#####Method
```php
getNearestPlacesMatrix($origin = '', $destination = '', $depart_date, $return_date, $currency = 'rub', $show_to_affiliates = true)
```

#####Parameters
```php
@param string    $origin              City IATA code.
@param string    $destination         City IATA code.
@param string    $depart_date         Depart date in format '%Y-%m-%d'.
@param string    $return_date         Return date in format '%Y-%m-%d'.
@param string    $currency            Currency of prices. Default value is rub.
@param bool|true $show_to_affiliates  false - all prices, true - prices found with affiliate marker
                                      (recommended). Default value is true.
```

#####Example

```php
$tickets = $ticketService->getNearestPlacesMatrix('LED', 'HKT', '2016-02-03', '2016-02-04');
```

***
 
###getWeekMatrix

Price calendar. Returns prices for dates closest to the ones specified.

#####Method
```php
getWeekMatrix($origin, $destination, $depart_date, $return_date, $currency = 'rub', $show_to_affiliates = true)
```

#####Parameters
```php
@param string    $origin              City IATA code.
@param string    $destination         City IATA code.
@param string    $depart_date         Depart date in format '%Y-%m-%d'.
@param string    $return_date         Return date in format '%Y-%m-%d'.
@param string    $currency            Currency of prices. Default value is rub.
@param bool|true $show_to_affiliates  false - all prices, true - prices found with affiliate marker
                                      (recommended). Default value is true.
```

#####Example

```php
$tickets = $ticketService->getWeekMatrix('LED', 'HKT', '2016-02-03', '2016-02-04');
```

***

###getHolidaysByRoute

The best offers on holidays from popular cities

#####Method
```php
getHolidaysByRoute()
```

#####Parameters
```php
none
```

#####Example

```php
$tickets = $ticketService->getHolidaysByRoute();
```

*** 

###getCalendar

Returns the cheapest non-stop tickets, as well as tickets with 1 or 2 stops, for the selected route for each day of the selected month.

#####Method
```php
getCalendar($origin, $destination, $depart_date, $return_date = '', $currency = 'rub', $calendar_type = 'departure_date', $trip_duration = 0)
```

#####Parameters
```php
@param string $origin         City IATA code.
@param string $destination    City IATA code.
@param string $depart_date    Depart date in format '%Y-%m-%d'.
@param string $return_date    Return date in format '%Y-%m-%d'.
@param string $currency       Currency of prices. Default value is rub.
@param string $calendar_type  Field for which the calendar is to be built.
                              Default value is departure_date. Possible values ["departure_date", "return_date"].
@param int    $trip_duration  Trip duration in days.
```

#####Example

```php
$tickets = $ticketService->getCalendar('LED', 'HKT', '2016-02');
```

***
 
###getCheap

Returns the cheapest non-stop tickets, as well as tickets with 1 or 2 stops, for the selected route with filters by departure and return date.

#####Method
```php
getCheap($origin, $destination, $depart_date = '', $return_date = '', $currency = 'rub')
```

#####Parameters
```php
@param string $origin      City IATA code.
@param string $destination City IATA code.
@param string $depart_date Depart date in format '%Y-%m-%d'.
@param string $return_date Return date in format '%Y-%m-%d'.
@param string $currency    Currency of prices. Default value is rub.
```

#####Example

```php
$ticket = $ticketService->getCheap('LED', 'HKT', '2016-02', '2016-03');
```

***

###getDirect

Non-stop tickets. Returns the cheapest non-stop tickets for the selected route with filters by departure and return date.

#####Method
```php
getDirect($origin, $destination, $depart_date = '', $return_date = '', $currency = 'rub')
```

#####Parameters
```php
@param string $origin      City IATA code.
@param string $destination City IATA code.
@param string $depart_date Depart date in format '%Y-%m-%d'.
@param string $return_date Return date in format '%Y-%m-%d'.
@param string $currency    Currency of prices. Default value is rub.
```

#####Example

```php
$tickets = $ticketsService->getDirect('MOW', 'JFK', '2016-02', '2016-03');
```

***
 
###getMonthly

Cheapest tickets grouped by month

#####Method
```php
getMonthly($origin, $destination, $currency = 'rub')
```

#####Parameters
```php
@param string $origin      City IATA code.
@param string $destination City IATA code.
@param string $currency    Currency of prices. Default value is rub.
```

#####Example

```php
$tickets = $ticketsService->getMonthly('MOW', 'JFK');
```

*** 

###getPopularRoutesFromCity

Returns most popular routes for selected origin

#####Method
```php
getPopularRoutesFromCity($origin)
```

#####Parameters
```php
@param string $origin City IATA code.
```

#####Example

```php
$tickets = $ticketsService->getPopularRoutesFromCity('LED');
```

***

###getAirlineDirections

Returns the routes that an airline flies and sorts them by popularity.

#####Method
```php
getAirlineDirections($airline_code, $limit = 30)
```

#####Parameters
```php
@param string $airline_code Company IATA code.
@param int    $limit        Number of records. Default value: 30. Max value: 1000
```

#####Example

```php
$direction = $ticketsService->getAirlineDirections('SU', 10);
```