# What is Art-Net?

_"Art-Net is a royalty-free communications protocol for transmitting the DMX512-A lighting control protocol and Remote Device management (RDM) protocol over the User Datagram Protocol (UDP) of the Internet protocol suite. It is used to communicate between "nodes" (e.g., intelligent lighting instruments) and a "server" (a lighting desk or general purpose computer running lighting control software)."_ Art-Net - Wikipedia (15.12.2021, https://en.wikipedia.org/w/index.php?title=Art-Net&oldid=1030850549)

### What does that mean for us?

Art-Net transmits the signal for controlling lights, particles, etc. Therefore we will have to establish a connection between our Minecraft server (client) and the lightdesk software (server).

### How do we do that?

Depending on your software you will have to go to the network section and check which IP its using for Art-Net. For example MagicQ has that under Setup -> Network -> IP address

That IP address has to be entered into the plugins config file `config.json` under "ArtNet.Ip". Leave the port as is.