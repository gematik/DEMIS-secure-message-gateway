<div style="text-align:right"><img src="https://raw.githubusercontent.com/gematik/gematik.github.io/master/Gematik_Logo_Flag_With_Background.png" width="250" height="47" alt="gematik GmbH Logo"/> <br/> </div> <br/>    

# Release Notes Secure-Message-Gateway

## Release 2.0.0
- multiplatform support added 

## Release 1.1.2
- Updated minor/patch versions of dependencies
- updated docker base image to gematik1/osadl-alpine-openjdk25-jre:1.1.4
- updated spring-parent to 4.1.19
- switched to jackson 3

## Release 1.1.1
- updated spring-parent to version 4.1.11
- updated base-image to 1.0.7
- added vex documents
- Updated minor/patch versions of dependencies

## Release 1.1.0
- updated jvm params and secret handling in helm charts
- Replaced pod anti-affinity with topology spread constraints for pod distribution
- fixed handling of falsy custom environment variables (false, 0) in helm chart

## Release 1.0.0 
- updated base-image and updated from java 21 to java 25
- Removed istio helm chart
- Initial version
- Implemented rest interface for receiving messages (notification, error, and status)
- Removed queue configurations
- message encryption
- Adapted to new HTTP headers for routing
- Upgraded to spring boot 4
- Added secret mapping for seperate rabbitmq user, password and vhost
- wait for message broker confirmation
- Added observation for rabbit template