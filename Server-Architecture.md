# Server applications
There are currently three server applications to run the game itself, which are:

* Login Server
* Realm Server
* World Server

![](https://github.com/Kyoril/mmo/blob/develop/doc/MMO_Network.png)

# Login Server / Auth Server
The login server handles player authentication from the game clients and creates session keys which can be used to authenticate players on realm servers later on.
The login server also communicates with realm servers to exchange data. Realm servers never ever have direct access to the login server database.

# Realm Server / Char Server
A realm server stores character data and represents a persistent world. It connects to a login server (and needs to authenticate itself there) to verfiy connecting game clients use valid session keys on login.
A realm server hosts multiple world servers which are connected as clients to the realm as well and handle the actual gameplay. World servers need character data from the realm and may update character data.

# World Server
A world server hosts one or multiple map instances. There are at least two map instance types: Persistent and Inpersistent. Persistent maps are things like continents, whereas inpersistent maps are dungeons and stuff like that. The world server doesn't accept player connections directly but uses the realm server as proxy server for the game clients.
A world server may connect to multiple realms to allow for serving multiple realms and technically even allows for cross-realm gameplay features if those are needed.