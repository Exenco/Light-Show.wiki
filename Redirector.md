### What is the Redirector for?
If you use the plugin on a properly hosted server, the controller and plugin (in most cases) won't be in the same network. Thus, the sent information by the controller is not reaching the plugin. Client-server communication relies on ports. By default those ports are open in your local internet (intranet) and closed in the public internet. Therefore, if you want to use the plugin on a non-locally hosted server, while still controlling from your machine, you need to open those ports. Having a port open without any security like that, however, is a security risk. That is where the Redirector comes into play.

### What does it do?
The Redirector is a standalone program to be run on a local machine that reads the information sent by your controller and forwards it to all the specified addresses. For every server you want the information sent to, enter the server IP and click add.

### You mentioned security?
Correct, simply put open ports can be abused so the recommendation definitely is to use a SSH-Tunnel, VPN or similar. When that is not possible: The Redirector encrypts the message with AES to make it secure. As most encryption algorithms this is only secure if the key and IV you use are random. Unless you want people to possibly hijack your show, view them as a password: non-trivial and don't share them. The encrypted message is now sent over to the plugin which decrypts and interprets the message. Any invalid message is discarded, making sending information possible for everyone with the key and practically impossible for everyone without the key.

### Guide
1. Run the program.
2. Enter the IP your controller tells you it is using for broadcasting Art-Net in the "Read Address" fields.
3. Enter the IP of your server in the "Write Address" fields and click "Add". (Use key `Del` to remove an element from the list)
4. Generate/think of a random key and IV and enter them in their fields.
5. Go into the plugins `config.json` ArtNet section and set `Server` to `true`.
6. Also enter key and iv in the config.
7. Start the Minecraft server.
8. Click button "Start" in the Redirector.
9. Execute `/show start`.

Depending on how experienced you are the order may change.