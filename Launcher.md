Version compatibility: 1.9

# Technologies
The Stereum Launcher is using [electron](https://www.electronjs.org/) and [VueJS](https://vuejs.org/). Please review the `package.json` for details on which frameworks it depends on.

## Supported OS
* Linux (experimental) using [snap](https://snapcraft.io/)
* MacOS (Intel & Apple-Silicon)
* Windows 10 & 11

## Security

### SSH
The launcher connects via SSH to the Stereum Ethereum Node. To access the control center, grafana monitoring and prysm UI 3 ssh tunnels are used. They listen on localhost only on ports 8081, 8082 and 8083.

### Control Center API-Key
It sets an api-key on the node which the control center checks when receiving reading or writing requests.

### External Links
All links not hosted by the control center docker container are opened in the default browser to make the url transparent to the user and prevent attacks by luring the user on malicious pages.