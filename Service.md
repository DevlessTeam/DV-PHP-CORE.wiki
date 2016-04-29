#Services are data or logic piecies that are created, can be swapped extreacted and come together to provide an app with functionality.

The core structure of a service comprises of :
*  Db Service
*  Script Service

#Db Service
The Db service provides the user with the ability to create sql and no sql schema as well as create and access data records   ([more]('#')) 

#Script Service 
The script service makes it possible for users to define native logic(php) as well over the cloud sand boxes.These logic piecies can be attached to DB events or even other script call events ([more]('#')) 

#Service Table structure (Service Definistion) 
* service name
* Servie description
* service type
* db_connector
* script
* pre_script
* post_script
* is_active
* num_calls
