### Difficulty level
Overall, compared to iP, if iP was considered a 10/20, then this project 
would be a 17/20.

### Challenges faced
The prominent challenge faced was trying to get UI testing to work using Monocle.
As Monocle support ended at JDK 12. While we spent a couple of days diagnosing why
the headless testing environment on GitHub Action kept failing. 

### Effort required

More effort was spent on implementing Transaction features compared to AB3 features

One prominent example would be `find` command in AB3 vs `findTxn` command in SpleetWaise
In the specification of the `find` command, only the Names parameters are used to filter the list of persons. This was easily done using a single class called `NameContainsKeywordsPredicate`
Meanwhile, in, the specification of the `filterTxn` command, it required the ability to filter by multiple different parameters such as by description, amount, status, person and in any combination. This led to the creation of a modular filterpredicate system where new `*FilterPredicate` classes can be easily added. This implementation method resulted in the current 7 FilterPredicate classes and a FilterCommandPredicate to wrap the different Predicates together. This also meant that each `*FitlerPredicate` class has its corresponding test cases to write as well.
This is just one case that more effort was placed into implementing a Spleetwaise feature compared to AB3.

One upside from the above implementation is that some of the FilterPredicate classes are reused which helps to reduce code complexity and duplicate code in the UI side of SpleetWaise

### Achievements of the project
