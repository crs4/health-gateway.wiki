# Introduction

## Health Gateway Pilot: Project Aim
This Project is a pilot study focused on the creation of best-practices, from a technical and a legal point of view, to enable automatic clinical data transfers from public and private institutions to one or more repository selected by a citizen. The basic idea is that people are the owners of their data and must have the possibility of managing them, deciding directly all the aspects connected to data storing and sharing. In this model, a person can decide to automatically transfer the data to the desired destinations (dropbox-like repositories, clinical trials, apps, ...), selecting the kind of data to transfer and the time constraints and giving a specific consent, which can be revoked in any time. This implies the definition of a model for a structured and dynamic consent, allowing a person to directly control targets, treatment and purposes for each single data, coming from different sources. This paradigm implies a deep analysis about security, privacy and about ethical, legal and social implications connected to data consent and management, from acquisition to destination.

This Project is a pilot, focused on exploring security aspects and legal implications. From the technical point of view, it will be designed a generic architecture with a central core (Health Gateway) devoted to ensuring consent management and secure transfer from a generic source to a generic destination. Mechanisms about secure authentication, consent confirmation and secure data transfer will be analyzed. From the legal point of view, the whole process will be analyzed considering the present legislation perspective (Italian and international), to develop a valid legal protocol to enable data transfer according to the citizens will. The Project results include the development of a reference implementation, compliant with the legal protocol developed and connected to the Sardinian Region General Practitioner Information system.

## Architecture General Overview

### Main components 
The platform main components are:
* **Destination**: a Destination is a system where a person would like to forward a set of her/his data from a Source.
  * **Destination** Endpoint: it is a module of the Destination enabling it to receive the data from the authorized Sources. It is composed of the following subcomponents:
    * **Destination HGW API**: the module which interacts with the API exposed by the Health Gateway to create, delete and manage data flows authorized by the person;
    * **Destination Connection Module**: the data driver which receives the authorized data from the Sources.
* **Source**: a Source is a system which holds person’s data and is authorized by the person to release a set of data to Destinations. 
  * **Source Endpoint**: it is a module of the Source enabling it to send the data to the authorized Destinations. It is composed of the following subcomponents:
    * **Source HGW API**: the module which interacts with the API exposed by the Health Gateway to create, delete and manage data flows authorized by the person;
    * **Source Connection Module**: the data connection driver which retrieve the authorized data from the Source.
* **Health Gateway (HGW)**: the Health Gateway acts as an intermediary to allow a person to authorize the exchange of her/his data between Destinations and Sources. It also handles data routing from Sources to Destinations. It is composed of three subcomponents:
  * **Health Gateway Frontend**: it manages the communications with the Destinations; it exposes an API which enables the person to open, authorize, modify or delete a data flow, redirecting the person to the Consent Manager, after her/his secure authentication on the Identity Provider; it notifies the Health Gateway Backend with the results of the identification/authorization steps to allow the system to perform and complete the operation requested by the person (as data flows opening, modification,...).
  * **Health Gateway Backend**: it manages the communications with the Sources; it receives the authorized requests for operations to be performed on data flows (as data flows opening, modification, ...) from the Health Gateway Frontend and forwards them to the Source Endpoint
  * **Health Gateway Dispatcher**: it handles data dispatching from Sources to Destinations
* **Consent Manager**: the Consent Manager is the system that handles the authorization process. It informs the person about the data that will be exchanged between a Destination and the Sources and allows her/him to accept or not the data transfer. It also handles authorization for modification or revocation.
* **Identity Provider**: the Identity Provider identifies the person and provides her/his data to permit the Source to match its patients data to the person the data flow is related to.

### Main Concepts
The main concepts are:
* **Profile**: it is a tree data structure (as, for example, an openEHR archetype) defining what data the person authorizes to be sent to a Destination.
* **Channel**: a Channel object, identified by a unique Channel ID, is defined by the quadruple: (Source Endpoint, Destination Endpoint, Profile, Person ID). When a Channel is active the person’s data specified by the Profile are sent from the Source Endpoint to the Destination Endpoint. All channels have a validity time duration range associated to them. It has to be noticed that only the Consent Manager has the full control and knowledge of all Channel objects metadata. The other involved actors only know a subset of them: 
  * A Source Endpoint only knows Profile, Person ID and Channel ID
  * The Dispatcher only knows Channel ID and Destination ID
  * A Destination only knows the Channel ID
* **Flow Request**: it is a request from a Destination to the Health Gateway to start the process of opening one or more Channels for a person
* **Consent**: authorization related to a Channel and given by a person, to transfer her/his data, as selected by the channel Profile, from a Source to a Destination. 
* **Connector**: A Connector is an object, associated to a Channel, created through a request sent by the Health Gateway Backend to the Source Endpoint. A Connector enables the delivering of a person’s data, according to the Profile and Destination of the associated Channel. Its life-cycle corresponds to the one of the Channel associated: when it expires the Source Endpoint stops sending the related data.

### High-level Process for a Data Flow Opening
#### Preconditions
* The Destinations are registered as possible data targets in the Consent Manager
* The Sources are registered as possible data origin in the Consent Manager
* The Health Gateway and the Consent Manger are connected to the same Identity Provider which is recognized by the Sources as a trusted person demographics owner
* The Destinations, the Sources and the Consent Manager share a set of valid Profiles among which the person can choose to decide which data she/he wants to share

#### Description
A person who wants to allow a data flow to a Destination enters in the Destination user-interface, selects the data Profiles and starts the process to authorize the Destination to receive her/his clinical data. The Destination inserts a Flow Request (about the Profile requested) in the Health Gateway Frontend, which redirects the user to the Identity Provider, to perform the authentication, and then to the Consent Manager. The Consent Manager shows the Consents corresponding to the Profile initially chosen and the user selects the set of authorizations she/he wants to confirm and the list of data Sources. The Consent Manager activates the Channels and redirects the person’s User Agent to the Destination via Health Gateway Frontend. Asynchronously, the Health Gateway Frontend sends a request to the Health Gateway Backend to open Connectors in the Source Endpoints. Before opening a Connector, the Source Endpoint must query the Consent Manager in order to ensure that there is an active consent for the Connector’s associated Channel. If the Consent Manager confirms there is an active Consent associated to the Channel, the data flow can begin, according to the Consent parameters (data profile, duration, ...).