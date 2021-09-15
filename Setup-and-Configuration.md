# Requirements

* An OMOP CDM Database in a supported version.
* A means to deploy Java WARs, either directly (Tomcat) or through a Docker image.

Please note that the [Deployment with Docker] page provides a step-by-step walkthrough which includes setting up an OMOP CDM database.

# Getting Started

To begin setup of OMOP-on-FHIR, you should pull the main OMOP-on-FHIR repository with the following command:

`git clone --recurse-submodules https://github.com/omoponfhir/omoponfhir-main.git`

This will pull the primary OMOP-on-FHIR repository and the sub-modules for the default FHIR and OMOP CDM versions (FHIR r4 and OMOP CDM v6.0). This also provides the central pom.xml which allows for the building of the complete OMOP-on-FHIR WAR along with files supporting Docker deployments.

# Setting FHIR and OMOP Versions

OMOP-on-FHIR is a component based architecture consisting of three parts: the FHIR server module, the mapping module, and the database interaction module. Each version of FHIR (as the FHIR server module) and each version of OMOP (as the database interaction module) is maintained as a separate component within its own GitHub repository, with mapping modules between each possible version of both. As such, the mapping module specified must align with the FHIR and OMOP versions specified on both ends.

The component modules are set within the central **pom.xml** file from the OMOP-on-FHIR Main repository. Lines 36-40, enclosed in the <modules> tag, is the section that must be modified to set the versions. The default settings are as follows:

```
	<modules>
		<module>omoponfhir-omopv6-jpabase</module>
		<module>omoponfhir-omopv6-r4-mapping</module>
		<module>omoponfhir-r4-server</module>
	</modules>
```
Here you can see how the versions line up between the FHIR R4 Server and the OMOPv6 JPA Base modules through the OMOPv6 to R4 mapping module. Each potential module can be found within the [OMOP-on-FHIR GitHub organization (https://github.com/omoponfhir)](https://github.com/omoponfhir). If you switch out modules to other versions, you must then pull the appropriate repository into the OMOP-on-FHIR Main local folder you originally cloned to such that the other repositories are provided as sub-folders in the same way the default modules are locally.


To provide an example, if you wished to setup an OMOP-on-FHIR server using FHIR DSTU 2 and OMOP CDM 5.3, you would locate the following three repositories:
* [[https://github.com/omoponfhir/omoponfhir-dstu2-server]]
* [[https://github.com/omoponfhir/omoponfhir-omopv5-dstu2-mapping]]
* [[https://github.com/omoponfhir/omoponfhir-omopv5-jpabase]]

From within the OMOP-on-FHIR local clone you would perform a git clone on each of these repositories, and edit the **pom.xml** file as follows:

```
	<modules>
		<module>omoponfhir-omopv5-jpabase</module>
		<module>omoponfhir-omopv5-dstu2-mapping</module>
		<module>omoponfhir-dstu2-server</module>
	</modules>
```

# Configuring Environment Variables

Please note that setting environment variables will vary depending on your deployment method. For Docker, please see the [[Deployment with Docker]] walkthrough for an example. Most deployments will want to set every variable except for any unused authorization related variables and the optional concept mapping path.

* SERVERBASE_URL="[your_server's_base_url]"
  * The server base URL. This must be set if your server is behind a proxy to allow for full functionality (for example, canonical resource URLs and some SMART-on-FHIR related urls). If it is not set, local host is used as a default.
* JDBC_PASSWORD="[your_password]"
  * Sets the password for the JDBC connection to the OMOP CDM Database.
* JDBC_USERNAME="[your_username]"
  * Sets the username for the JDBC connection to the OMOP CDM Database.
* JDBC_URL="jdbc:..."
  * Sets the URL for the JDBC connection to the OMOP CDM Database.
* SMART_INTROSPECTURL="http://[your_omoponfhir_host]/smart/introspect"
* SMART_AUTHSERVERURL="http://[your_omoponfhir_host]/smart/authorize"
* SMART_TOKENSERVERURL="http://[your_omoponfhir_host]/smart/token"
  * These three variables set the URLs for SMART-on-FHIR functionality.
* AUTH_BEARER="[your_token]"
  * A static bearer token that you may set which has full access scope for SMART-on-FHIR.
* AUTH_BASIC="[your_username]:[your_secret]"
  * A basic authorization username and password combination to access the FHIR Server. This will be requested for queries made directly to the FHIR server.
* FHIR_READONLY="[True or False]"
  * A boolean value in the form of "True" or "False" which specifies the read only property for the FHIR Server. If set to False, the server will not allow writing posted FHIR resources to the OMOP database.
* _(optional)_ MEDICATION_TYPE="[local or link]"
  * This variable controls how to handle a MedicationRequest resource's related medication. Setting this to 'local' provides the medication as a contained resource. 'link' provides a reference to a Medication resource. Set this to an empty string or do not include the environment variable to provide the medication as a CodeableConcept.
* _(optional)_ LOCAL_CODEMAPPING_FILE_PATH="[path]"
  * If you wish to load local code mapping to the OMOP concept table, set the path to the file here.
