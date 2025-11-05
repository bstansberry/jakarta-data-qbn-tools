# Annotation Processor for the Jakarta Data 1.0 Addendum Specification

**Deprecated**

This project provides an annotation processor to support use of the deprecated Jakarta Data 1.0 Addendum specification in conjunction with a Hibernate Data Repositories implementation of the main Jakarta Data 1.0 specification. The processor handles interfaces marked with the `jakarta.data.repository.Repository` annotation that include methods that are not annotated with other Jakarta Data annotations and that have signatures that conform to the "Query by Method Name" requirements of the Jakarta Data 1.0 Addendum specification. The tool will generate a subinterface with the same name as the `@Repository` annotated interface, but with `$` appended to the interface name. The subinterface will override the superinterface methods with variants that have the appropriate Jakarta Data 1.0 annotations added, making them suitable for processing by Hibernate Data Repositories tooling.

The Jakarta Data 1.0 Addendum specification is deprecated with no plans to provide a subsequent version to align with later Jakarta Data versions. Implementors of later versions of Jakarta Data will not be required to support the Jakarta Data 1.0 Addendum requirements. Accordingly, the maintainers of this project have no intention of updating it beyond what's needed to comply with the Jakarta Data 1.0 Addendum specification when used in combination with a Jakarta Data 1.0 compliant version of Hibernate Data Repositories.

Users of this tool should instead adapt their `Repository` interfaces to not rely on Query by Method Name and instead apply the appropriate Jakarta Data annotations to their interface methods.

