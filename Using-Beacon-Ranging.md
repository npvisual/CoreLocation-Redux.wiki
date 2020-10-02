# How to use Beacon Ranging with CoreLocation-Redux

To make it easier to use Beacon Ranging, this app was configured with the same [Beacon UUID](https://developer.apple.com/documentation/corelocation/clbeacon/3183017-uuid) as the one defined in Apple's [sample project](https://docs-assets.developer.apple.com/published/f7b8f0ca91/RangingForBeacons.zip) in the Core Location documentation on [Ranging For Beacons](https://developer.apple.com/documentation/corelocation/ranging_for_beacons) : 

> let beaconUUID = UUID(uuidString: "E2C56DB5-DFFB-48D2-B060-D0F5A71096E0")

So... you can use **a first device** (gotta be a physical device !) to run as the Beacon sample application and configure it to be a Beacon...

<img src="https://user-images.githubusercontent.com/3268395/94934144-f5c40c80-0490-11eb-8420-982557bfa426.jpg" alt="Beacon Sample - Configure Beacon" width="300">

... and then turn it on (don't change anything else) : 

<img src="https://user-images.githubusercontent.com/3268395/94934145-f5c40c80-0490-11eb-8290-203fcc97e5c6.jpg" alt="Beacon Sample - Enable Beacon" width="300">

You can then use **a second device** to run CoreLocation-Redux. Turn on Beacon Ranging in the _Region Monitoring section_ first.

<img src="https://user-images.githubusercontent.com/3268395/94934141-f492df80-0490-11eb-8195-64f26fb1a767.PNG" alt="CoreLocation-Redux - Activate Region Monitoring" width="300">

If you're close enough to the first device, you should see the Info section showing : 

> Info : Inside CoreLocation-Redux

The last step is to go to the _Beacon Ranging section_ below and turn on Beacon Ranging.

<img src="https://user-images.githubusercontent.com/3268395/94934143-f52b7600-0490-11eb-9425-c879b8c7eb5d.PNG" alt="CoreLocation-Redux Activate Beacon Ranging" width="300">

You should see in the Info section that beacon UUID with a signal strength (rssi = -43db in this screenshot)