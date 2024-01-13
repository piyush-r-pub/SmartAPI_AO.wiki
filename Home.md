Welcome to the SmartAPI_AO wiki!
SmartAPI is intended to leverage Angel One Smart API to build your trading platform quickly. This code uses Angel One's old sdk and hence it is based on older version of .Net framework. As AngelOne stopped releasing new sdk , all retail traders are facing issues due to 2 factor authentication and token generation. I have incorporated below changes to their sdk code base:
1. Added method to SmartAPI to use TOTP and MPIN for token generation and login.
2. Added Example project to use SmartAPI login and GetCandle data for thirty minute timeframe.
3. Added  config file to configure clientid,pin and apikey.

Steps to enable TOTP to use this codebase:
1. Please enable TOTP feature of AngelOne.
2. Scan QR code received in Step 1 on any Authenticator app to generate totp.
3. Run the above code and enter totp from Authenticator app in commandline.
4. Boom Boob!! All works.

Please note, this is old version of sdk using old .net framework. I made changes to it so that users who are using old sdk can continue using it and generate tokens to get data for their trading platform. I will soon release new version with latest .Net version and completely revamp this code following standard software development practices and patterns.