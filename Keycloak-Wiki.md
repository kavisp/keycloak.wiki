**version - 3.1.0**
## Booting up the keycloak server 
* standalone.sh in the bin directory
* starting keycloak on a different port : use 'jboss.socket.binding.port-offset' property
* ./standalone.sh -Djboss.socket.binding.port-offset=100

## Adding a new user 
* add-user-keycloak.sh

## Managing realms
* Top left corner dropdown. Create a new realm - demo

## Managing users
* Left side bar - Users

## The realm url
'http://localhost:8080/auth/realms/${realm_name}/account' 


