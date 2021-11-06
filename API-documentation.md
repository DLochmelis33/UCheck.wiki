## Data classes

The classes used to store logical entities are located in the `models/` folder. The most important are:
* `Item` - a single entry in a check (i.e. name, price)
* `Check` - info about a check (i.e. items, time, store)
* `Store` - store properties (i.e. address, name of chain)

Others are supplementary and mostly speak for themselves. However, some of them need a brief extra description:
* `Rating` - abstraction for calculating average rating
* `Review` - abstraction for a single rating of a user
* `ItemInStore` - a convenience class for return type of some methods
* `Filter` - a wrapper for multiple predicates to filter the items

## Interfaces

// TODO