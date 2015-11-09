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

***

In April, 2015, support was added for _hybrid tables_. Hybrid tables allow data in a relational database to be "enhanced" by adding derived rows and columns, outside of the DBMS. The developer needs only provide a JDBC-style connection string and am SQL query to retrieve data. The resultant result set is used as the base for the TMS table, after which, additional rows and columns can be added through the regular APIs. 

See the [Javadoc](http://cdswindell.github.io/tms/doc/org/tms/api/factories/TableFactory.html) on the DBMS Table Creation factory methods for the APIs to create hybrid tables.

***

Work began on the Java implementation of TMS in early November, 2014. It was "released" as a public Github project on February 24, 2015. Initial functionality includes:
* Complete APIs to create and manipulate Table Contexts, Tables, Rows, Columns, Subsets, Derivations, Table Cell validators and transformers, and Event Listeners
* Support for _hybrid tables_, where data managed in an RDBMS and standard TMS derived rows and columns are integrated, allowing _ad-hoc_ analysis of DBMS data 
* Rich library of math, trigonometric, statistic, and distribution functions, as well as data transformation and linear regression support (click [[here|Builtin Operators & Functions]] for an expanded list).
* Configurable thread pools in which pending derivations can execute, and listeners are fed events
* APIs to create and register new table operators and to overload existing operators to support derivations on custom Java datatypes
* Maven support

## Future Development Plans
There are three major development goals for the near term:
* Develop complete [Javadoc](http://cdswindell.github.io/tms/doc/) for all existing APIs
* Develop basic persistence APIs to allow tables to be read from and saved to disk
* Basic GUI/Visualizer to help demonstrate functionality

Longer-term development goals include:
* Interface to `JasperReports` or other PDF/report generation software
* Import/export to Excel (including support for derivations) and CVS files
* RESTfull APIs to support web server integration and interaction