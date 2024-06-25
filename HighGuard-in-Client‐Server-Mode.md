
Run the following commands (in order):

In **server**:

`npm start`

The server will ask for your DCRGraphs credentials the first time you run it. The credentials will be stored under `server/monitor/datastore/` directory as a sqlite database.

In **client**:

`npm start`

Go to the following address in your browser (or alternatives that were used if port 3001 is unavailable), and use the monitor web interface:
[http://localhost:3000](http://localhost:3001)

Fill the forms inputs from top to down for it to work properly.

### Using HighGuard Standalone CLI Monitor

Run the following CLI command using the options in the table below:

```sh
node server/monitor/monitorCLI.js
```

Use the following options with the HighGuard Standalone CLI Monitor:

| Option          | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | Required |
| --------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| `--help`        | Show help                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | No       |
| `--version`     | Show version number                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               | No       |
| `--address`     | The address of the deployed contract                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | Yes      |
| `--dcrID`       | The DCR model identifier from DCRGraphs.net website                                                                                                                                                                                                                                                                                                                                                                                                                                                               | Yes      |
| `--simID`       | The identifier of the specific simulation you want to model this contract against. This identifier is retrievable by going to address [https://repository.dcrgraphs.net/api/graphs/${dcrID}/sims/](https://repository.dcrgraphs.net/api/graphs/${dcrID}/sims/) replacing ${dcrID} with the ID of the model you are trying to monitor against                                                                                                                                                                      | Yes      |
| `--ABIFileName` | The name of the contract ABI file (for example: PiggyBank.json). You should first put this file in the path `server/monitor/contracts/json-interface`                                                                                                                                                                                                                                                                                                                                                             | Yes      |
| `--contract`    | The contract parameter                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            | Yes      |
| `--paramap`     | Supply parameter mapping for function calls to DCR graphs semantics for any transaction. The same file name as ABIFileName will be looked up in `server/monitor/contracts/paramaps/` directory. Format of the required json file: <br> `{` <br> `   "functionName": {` <br> `        "paramName": {` <br> `              EVMType: "...",` <br> `              DCRType: "...",` <br> `              DCRNodeID: "..."` <br>`   }`<br> `"roleSetter":true ` <br> `"roleVariableIdentifier":"owner"` <br> `}`<br> `}` |
|                 | No                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |

#### Example command usage:

```sh
node monitorCLI.js --address 0xB343f140a4426dc4eb40C2aFCe777D0509e4dCC0 --dcrID 1700559 --simID 1925367 \
--ABIFileName PiggyBank.json --contract PiggyBank
```


### Screenshot of the tool web interface (client)

![HighGuard Screenshot](https://raw.githubusercontent.com/mojtaba-eshghie/HighGuard/main/client/public/Screenshot%202023-06-21%20at%2016.32.03.png)
