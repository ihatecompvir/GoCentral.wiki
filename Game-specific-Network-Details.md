Each Rock Band game uses a different port and access key to connect to its master server. Here is a list for the games that have been looked at so far. It should be noted that the secure port is defined by the server itself - the game will accept any secure port when it receives the station URL for the secure server, but the standard Harmonix uses is 1 higher than the authentication port.

Older games that aren't Rock Band 3 use an older version of the protocol.

## All Games
* RC4 Key: CD&ML

The RC4 key is used to encrypt and decrypt the payload of data packets. It is unknown what CD or ML stand for (likely **C**arl **D**ionne and **M**artin **L**avoie, the co-founders of Quazal Technologies) but this same key is used in virtually all games utilizing Quazal Rendez-Vous.
## Rock Band 3
### PS3
* Access Key: bfa620c57c2d3bcdf4362a6fa6418e58
* Auth Port: 16015
* Secure Port: 16016
* User Password: `PS3NPDummyPwd`

### Wii
* Access Key: e97dc2ce9904698f84cae429a41b328a
* Auth Port: 18010
* Secure Port: 18011
* User Password: Console Friend Code (e.g. `1234567890123456`)

### Xbox 360
* Access Key: d52d1e000328fbc724fde65006b88b56
* Auth Port: 7020
* Secure Port: 7021
* User Password: `LSP PASSWORD`

_Note:_ The Xbox 360 utilizes the Xbox Live Server Platform (XLSP) for communication with the master server, and all traffic is encrypted through Microsoft's Secure Gateway server.

## The Beatles: Rock Band
### PS3
* Access Key: 88808fd91016c8f2ce3670ca1216a113
* Auth Port: 16005
* Secure Port: 16006
* User Password: `PS3NPDummyPwd`

## Green Day: Rock Band
### PS3
* Access Key: bf99796d6674ef63697f453296d7934c
* Auth Port: 16010
* Secure Port: 16011
* User Password: `PS3NPDummyPwd`

## Rock Band 2
### PS3
* Access Key: Ey6Ma18
* Auth Port: 30825
* Secure Port: 30826
* User Password: `PS3NPDummyPwd`

### Wii
* Access Key: Hc5sWq8x
* Auth Port: 30845
* Secure Port: 30846
* User Password: 
