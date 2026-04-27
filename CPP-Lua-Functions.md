There's two kinds of CPP/Lua functions:
- CPP->Lua functions, "Gameplay Functions".
  - Global functions defined in Lua, and are queried and called by CPP.
    - callbacks for user-defined code
    - things like exposing device features to lua
- Lua->CPP functions, "Engine Functions"
  - Engine functions are defined and registered in CPP, and called by Lua.
    - performance-intensive operations like rendering
    - exist in the `myrtle` table (i.e. `myrtle.foo()`)

# Network functions
## Gameplay Functions (in Lua)
### `myrtle_on_peer_discovery(peerAddr)`<br>
Called when a peer is discovered.
You can do things like streetpass, or even queue up a message to send back out in response

`peerAddr` is the 6-byte MAC address of the device as a string.<br>
<br>

### `myrtle_on_peer_lost(peerAddr)`<br>
Called when a peer has not responded past a set time.
This is just so Lua can clean up whatever it needs to

`peerAddr` is the 6-byte MAC address of the device as a string.<br>
<br>

###  `myrtle_on_packetrecv(peerAddr, packetId, packet)`<br>
Called when a gameplay packet is received.

`peerAddr` is the 6-byte MAC address of the device as a string.<br>
`packetId` is the Lua-defined id of the packet.<br>
`packet` is a Lua table containing Lua-defined data<br>
<br>

### `myrtle.sendMessage(peerAddr, packetId, packet)`<br>
Sends a message to a peer over the network

`peerAddr` is the 6-byte MAC address of the device as a string.<br>
`packetId` is the Lua-defined id of the packet.<br>
`packet` is a Lua table containing Lua-defined data<br>
<br>
