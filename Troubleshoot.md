Find your bug/error here before reporting!

### My BOT doesn't send messages in my verification channel
* Make sure you have followed all the steps from [here](https://github.com/Cruze03/discord-utilities/wiki/Setting-Up-a-BOT-Account). Especially the last one.
* Make sure the BOT is having read and write permissions in the verification channel.

### My BOT is sending multiple messages in response of player in verification channel
* Make sure you're increasing the value of `sm_du_server_id` as you're putting the plugin in a new server.
* Re-check every server's `sm_du_server_id` value. Don't let more than one server have same value!

### I followed all the steps but my BOT stays offline
* Don't worry about that, it will still work. It stays offline!

### Players are getting verified but they don't get roles
* Make sure BOT has access to the specific role that is being given when player gets verified.