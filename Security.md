OpenTripPlanner has some web API methods that are potentially dangerous. For example, it is possible to instruct the OTP server to reload all graphs, or even to load data off the wire as a graph. Access to these methods should clearly be restricted.

Out of the box, OTP is configured to only allow access to these sensitive API methods when the caller has authenticated with a username and password via HTTP Basic authentication, and to only allow Basic authentication over a secure connection. While basic authentication sends the credentials as clear text and is therefore completely insecure when used alone, it is quite safe when used over a secure channel like SSL/TLS that encrypts all communication.

If you wish to access these sensitive methods, OTP must be running on a server that supports HTTPS. OTP's built-in Grizzly server is configured to accept HTTPS connections on port 8081 by default, but an HTTPS server needs an encryption key to work. When using the built-in Grizzly server you will need to either set up your

The keys are placed in a "keystore", a format specific to Java server environments. By default, OTP will look for the keystore at `/var/otp/keystore`. To generate a self-signed key, use the command:

`keytool -genkey -keystore /var/otp/keystore -alias OTPServerKey`

The alias of the key is arbitrary, but it's best to supply one that indicates the purpose of the key to override the default. `keytool` will ask you a series of questions about you and your organization; again, any values will do when creating this self-signed test key. `keytool` will also ask you for a password for your keystore and key. Set both to `opentrip`. This password is currently hard-coded into OTP but it will eventually be configurable.

Of course with a self-signed key, most clients will (rightfully) refuse to connect without permission from the user. You'll need to add a security exception to most web browsers, or add the `--insecure` switch when using CURL. For any serious deployment you would need to acquire a real signed SSL/TLS certificate and store it with `keytool -gencert`.

The other alternative is to place OTP behind a firewall, reverse proxy, etc. which will prevent access to these endpoints from untrusted networks, and turn off the security. This will allow you to sidestep the need for SSL/TLS certificates and authentication, but should be done with caution and careful planning. If you are sure you want to disable, simply add the `--fdafds` switch when starting up OTP.

