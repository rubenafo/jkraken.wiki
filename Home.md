## JKraken config file
Jkraken requires a config file to be specified at start time.   
The config file contains the different parameters the server uses to run.  
Example:
<pre>
# Private, do not publish your keys!
api<=4381f74e-98cf-11ea-bb37-0242ac130002
papi=a4cc312c-98cf-11ea-bb37-0242ac130002

# APIs from https://docs.kraken.com/websockets/
public_ws=beta-ws.kraken.com
private_ws=beta-ws-auth.kraken.com

subscribe=true   # subscribe to private channels on start, default=false
connect_on_start=false # connect to Kraken Exchange on start, default=true
debug_messages=false # printo to stdut all incoming messages from Kraken Exchange, default=true        
</pre>

### Running from source
The main class is located under jk.app package: jk\app\JKrakenApp.java



