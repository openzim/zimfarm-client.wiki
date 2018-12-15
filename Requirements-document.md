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

## Use case examples

* `zimfarm-client login --user=foo --pass=bar`, token is download, save in the local profile and used for each further command.

* `zimfarm-client show --status=pending`, show all jobs in pending status in list mode

* `zimfarm-client show --status=done --details`, show all jobs in done mode in table mode (with all details)

* `zimfarm-client add --reschedule=1M --worker="mwoffliner ..."` create a new periodic task to execute every month

* `zimfarm-client monitor --id=42` print on the output the log of the worker of the task with id 42, does not close the STDOUT is job is running.
