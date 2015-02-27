The TMS software is being released to the open source community to help others build powerful table-based applications. We are proud to help develop tools and frameworks that allow others to focus on their application content and building software to help real people to real work.

## Contributing
To get involved, share your ideas, and collaborate with us, head to our [[Contact|Talk to us]] page and 
connect with us via Skype, Github, or Email.

## Improve TMS
* [[Github Issues|https://github.com/cdswindell/tms/issues]] - report bugs and make feature requests
* Chat with us on Skype or Email, see our [[Contact|Talk to us]] page for details
* [[TMS wiki|https://github.com/cdswindell/tms/wiki]] - fork it to contribute tips, use cases, and documentation

## Current Status
Check here to see the current development status and where resources are being focused. This information will be updated as appropriate.

Work began on the Java implementation of TMS in early November, 2014. It was "released" as a public Github project on February 24, 2015. Initial functionality includes:
* Complete APIs to create and manipulate Table Contexts, Tables, Rows, Columns, Subsets, Derivations, Table Cell validators and transformers, and Event Listeners
* Rich library of math, trigonometric, statistic, and distribution functions, as well as data transformation and linear regression support (click [[here|Builtin Operators & Functions]] for an expanded list).
* Configurable thread pools in which pending derivations can execute, and listeners are fed events
* APIs to create and register new table operators and to overload existing operators to support derivations on custom Java datatypes

## Future Development Plans
There are three major development goals for the near term:
* Develop complete [Javadoc](http://cdswindell.github.io/tms/doc/) for all existing APIs
* Develop basic persistence APIs to allow tables to be read from and saved to disk
* Implement support for _hybrid tables_; tables where some data is stored in an RDBMS (such as MySQL) and others via TMS structures, but where derivations can be added to reference data of either type

Longer-term development goals include:
* Basic GUI/Visualizer to help demonstrate functionality
* Interface to `JasperReports` or other PDF/report generation software
* Import/export to Excel (including support for derivations) and CVS files
* RESTfull APIs to support web server integration and interaction