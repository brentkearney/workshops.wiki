I wanted to write down some ideas I have on how to implement the [rooming feature](https://github.com/brentkearney/workshops/projects/1#card-18590652) of Workshops, and this seems like as good a place as any. 

### Core functionality
As the [card](https://github.com/brentkearney/workshops/projects/1#card-18590652) outlines, the core functionality of the rooming feature should be:

* information about what rooms are available for staff to assign to workshop participants should be stored in the database, to make it easy for Workshops to be used to organize events at any venue.

* the interface should be intuitive and resistant to human error

* it should support overlapping event dates

* it should have a flexible structure for the unlimited possibilities of accommodation types


### Implementation ideas

* The data structure could be a multi-dimensional array, stored in the database (the [Settings](https://github.com/huacnlee/rails-settings-cached) feature can already provide this). To allow for various locations, each with their own set of rooms, it could have this structure:
```
{
   'Space 1' => [ 'room 1', 'room 2', 'room 3', ... ], 
   'Space 2' => [ 'room 1', 'room 2', 'room 3'...]
}

To take the example of one of the BIRS locations, the CMO, guests stay in hotels. Currently we use 2 of them. The staff must assign rooms to event participants. So the Room Setting for CMO might be something like:
```
{
   'Hacienda Los Laureles' => [ 'Suite 001', 'Suite 002', 'Suite 003'... ],
   'Hotel Angel Inn' => [ 'Room 102', 'Room 203', 'Room 304'... ]
}
```

One could choose to divide a space up, for example have a space for each floor of the same building:
```
{
   'Corbett Hall Floor 1' => [ 'CH 5011', 'CH 5012', 'CH 5012'... ],
   'Corbett Hall Floor 2' => [ 'CH 5021', 'CH 5022', 'CH 5023'... ],
}
```


