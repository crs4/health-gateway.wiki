# Control Layer
The Control Layer concerns all the operations to fulfill to create and activate the Channels between a Destination and one or more available Sources for a person. It is based on REST communications between the components of the system.

## Destination and Source enrollment
The Health Gateway can interact only with known Destinations and Sources. This means that they all have to be registered in the Health Gateway. In order to be enrolled, a Destination must be granted and validated by an Authority, which the Health Gateway trusts. This Authority releases a pair of key/certificate to the Destination.
As a result of the enrollment process, Destinations and Sources obtain different kind of data.
Destinations will have:
* **OAuth2 credentials**: a client_id and a client_secret, that must be kept secret, needed to obtain OAuth2 tokens to interact with the HGW Frontend REST API;
* **destination_id**: it is an ID that identifies the destination in the Health Gateway. It is also the Kafka topic name assigned to the destination;
* **RSA private and public key pair**: these are needed for the data payload encryption. The private key must be kept secret by the Destination, while the public key is sent to the Sources to encrypt the messages payload
* **Kafka client certs**: key/certs to use to connect to Kafka. Kafka is indeed configured using HTTPS and to accept connections only by known clients.

Sources will have:
* **source_id**: it is an ID that identifies the Source in the Health Gateway. It is also the Kafka topic assigned to the Source where it sends the data
* **Kafka client certs**: key/certs to use to connect to Kafka. As for the Destinations also the Sources needs them to connect to Kafka

## Channels Creation
The diagram in Figure 3 describes the operation to create Channels for a Destination for a person (i.e. it describes the Control Layer)

**NB** Add the figure here

The operations are the following:

1. The person enters the Destination web page with a User Agent and starts the process to authorize the Destination to get her/his clinical data
2. The Destination inserts a Flow Request in the HGW Frontend. It contains the Profile, the callback url and the flow_id which is an identifier of the Flow Request created by the Destination. 
3. The HGW creates the Flow Request which stays in PENDING status until the user authorizes it. It returns to the Destination a process_id and a confirmation_id: the process_id is the identifier of the Flow Request in the HGW and it will be used as the identifier of the messages sent to the Destination belonging to the Channels created. The confirmation_id is a temporary ID that the Destination needs to include as parameter to the HGW Frontend confirmation URL to confirm the request.
4. The Destination redirects the User Agent to the HGW Frontend confirmation url specifying the confirmation ID.
5. The HGW Frontend redirects the User Agent to the Identity Provider service to perform the authentication
6. The Identity Provider authenticates the person and sends to the HGW her/his demographics.
7. The HGW Frontend gets the list of Sources for the Profile from the Health Gateway Backend.
8. The HGW Frontend creates a Channel per Source in the Consent Manager. The Channels are in PENDING status. 
9. The Consent Manager returns a temporary confirmation_id to be sent to its confirmation url, in a similar way as done for the Flow Request confirmation.
10. The Health Gateway Frontend redirects the User Agent to the Consent Manager confirmation url.
11. The Consent Manager redirects the User Agent again to the Identity Provider to identify the person. This time the person doesn’t need to perform the login since she/he is already logged in.
12. The Consent Manager shows the Consents that the user has to confirm and the user selects the set of authorizations she/he wants to confirm and the list of Sources to authorize.
13. The Consent Manager sets the Channel to ACTIVE state and redirects the User Agent to the HGW Frontend which redirects again to the Destination callback page

Asynchronously the Health Gateway Frontend sends a request to the Health Gateway Backend to open Connectors in the Source Endpoints.
Before opening a Connector, the Source Endpoint MUST query the Consent Manager in order to ensure that there is an active Consent for the Connector’s associated Channel. If no active Consent has been returned, the Connector is not created, and an error response is sent back to the Health Gateway Backend.  

## Security
The Control Layer is secured by using HTTPS connection for all the communications among the components. 
Also, both the HGW Frontend and the Consent Manager are secured using OAuth2 client-credentials authentication ([https://tools.ietf.org/html/rfc6749#section-4.4](https://tools.ietf.org/html/rfc6749#section-4.4)). This means that a Destination Endpoint has to obtain an OAuth2 access token, before continuing the process of Flow Request creation.

# Data Flow Layer
The Data Flows Layer is related to the exchange of clinical data between the Sources and the HGW and the HGW and the Destinations, and it is based on Kafka. The HGW acts as a Kafka Consumer for all data provided by the Sources (producers), and acts as a Kafka Producer when providing data to the Destinations. A topic for each different Source (with a well-defined ID) will be created.
Some key aspects about the design and implementation of this Kafka-based data flow layer are the following.
* The Destinations and the Sources have assigned one topic. A Source sends data to its topic while a Destination consumes data from its topic. 
* Destinations can decide to consume its data in two ways: by implementing a Kafka Consumer for its topic or by using a REST API exposed by the HGW Frontend. The two options are mutually exclusive. 
* Source can decide to send messages using a Kafka Consumer or using a REST API exposed by the HGW Backend
* The Destinations doesn’t know the Sources from which the data come from, unless the Source itself inserts the information in the data payload.
* The Sources include the channel_id as the Kafka message key to allow the HGW dispatcher to route the message to the correct Destination.
* The HGW Dispatcher uses the process_id as the Kafka message key to allow the Destination to know to which person assign the message.
* The HGW Dispatcher is unaware of the data that transit between a Source and a Destination, since the payload of the message is encrypted by the Source and only the Destination can decrypt it. The only information that HGW Dispatcher knows is the Destination to which route the message.

The architecture is described in the diagram in Figure 4.

**NB:** Add the figure

## Overall data exchange process

The following are the steps to transfer data from a Source to a Destination
1. The Source encrypts the data using the Destination public key (see Data Encryption for the details)
2. The Source sends a message to its topic or using the REST API (i.e., the topic with name source_id) specifying the channel_id as the key
3. The HGW Dispatcher consume the message from the Source topic and gets the channel_id.
4. The HGW Dispatcher queries the Consent Manager for the status of the Channel
5. If the Channel is active the HGW Dispatcher queries the HGW Frontend for the process_id related to the channel_id
6. The HGW Dispatcher sends a message to the Destination’s topic (i.e., the topic with name destination_id) specifying the process_id as the message key
7. The Destination gets the message from its topic and decrypts it with its private key. It can consume messages directly from its topic implementing a Kafka Consumer or it can use the REST API of the HGW Frontend.

## Security

An important requirement of the Health Gateway is that the data transfer from a Source to a Destination must be secure and the data must be read only from the correct Destination; even the HGW must not be able to read the sensitive data of a message. To achieve this goal, the Health Gateway supports two levels of encryption:
* SSL encryption to connect and send data to the Kafka Broker;
* Encryption of data payload

With the first level of encryption it is guaranteed that messages sent from a Kafka Producer (Source) or to a Kafka Consumer (Destination) are encrypted: consequently, if they are intercepted by an attacker they cannot be decrypted. This level is implemented by Kafka itself using HTTPS protocol, so it’s just a matter of configuration. Moreover, to guarantee that only the correct clients can access to a specific topic, Kafka Broker is configured to use HTTPS client authentication and Access Control List to the topics. When a Destination is configured to consume messages as Kafka Consumer, the Kafka ACL permits only the Destination’s Consumer to access its topic. In the case of Destination is configured to use a REST API, the ACL is configured to give access to the topic just to the HGW Frontend. In this case it is guaranteed that only the correct Destination can get the data by using the OAuth2 protocol: the REST API requires an OAuth2 access token, which is associated to the Destination and so to the topic, and so the HGW Frontend knows the correct topic to use when it receives REST requests. 

The second level of encryption guarantees that the data that go through the HGW can be decrypted only from the correct Destination. During the instantiation of a Channel, the Source is provided with the Destination’s public key. When the Source sends a message, it uses the key to encrypt a symmetric key used in turn to encrypt the payload. In this way the Destination, and only it, can decrypt the symmetric key and then the message. Data encryption are described in details in Data Encryption section.

## Data Encryption

As said before the Source encrypts the data payload using the Destination public key.
What actually happens is that the data are encrypted using an AES key which is encrypted itself using the RSA public key of the Destination. When the Destination receives a message, it gets the RSA encrypted AES key, decrypts it using its private key and then decrypts the message using the AES key. It is to be said that the RSA decryption phase is computationally heavy, so it is possible to use the same AES key for more than one message and send a hash of the key included in the message. When the Destination receives the message, it checks if the hash is the same as the message before: if it’s not it decrypts the AES key and stores the hash and the key, otherwise it uses the same key as before, avoiding the RSA decryption of the key. The policy to use to change the AES key is left to the Source.
The overall payload will be structured as follow:
* 2 MAGIC BYTES (0xdf 0xbb) they indicate if the message is encrypted or not
* 3 bytes indicating:
  * the length of the AES key hash
  * RSA factor f so that f*128*8 evaluates to the RSA key size (in bits)
  * length of the AES initialization vector
* AES hash
* RSA encrypted AES key
* Initialization vector
* AES encrypted message

The methodology used is described [here](https://blog.codecentric.de/en/2016/10/transparent-end-end-security-apache-kafka-part-1/)