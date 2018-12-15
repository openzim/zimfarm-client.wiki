The zimfarm command line client allows to use the zimfarm infrastructure through its API.

## Functional requirements

Tools should allow to:
* Identify user (authentication)
* Filter existing jobs by
  * type
  * date
  * none
  * status
* Run an action on jobs in the filter
  * show in list mode
  * show in detail mode
  * delete
  * change status
  * print the worker log (ideally in real time)
* Add job with all the details (rescheduling included)

## Non-functional requirements
* Usable by non-tech people
* Works on Windows/Linux/MacOS
* Command line only
