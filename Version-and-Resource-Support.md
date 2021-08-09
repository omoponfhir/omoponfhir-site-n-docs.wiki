### PAGE IN PROGRESS

# Database Module Version Support
|   | 5.2 | 5.3.1 | 6.0 |
|---|-----|-------|-----|
| [omoponfhir-omopv5-sql](https://github.com/omoponfhir/omoponfhir-omopv5-sql) | Complete | Incomplete | Not Started |



# Resource and Profile Support
Note: R5 is not currently supported.

|         | DSTU2 | STU3 | R4 |
|-------------------------|-------|------|----|
| Patient* | Yes | Yes | Yes |
| US Core Patient Profile* | Yes | Yes | Yes |

* For read and search operations, the US Core Patient Profile is always returned in place of a base Patient resource in order to support elements within the OMOP CDM schema which are captured by US Core extensions.