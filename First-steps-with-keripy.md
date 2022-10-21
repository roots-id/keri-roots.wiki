This page documents our initial journey with [keripy](https://github.com/WebOfTrust/keripy).

Our ultimate goal can be described with the following figure from Sam Smith's paper [Universal Identifier Theory](https://github.com/SmithSamuelM/Papers/blob/master/whitepapers/IdentifierTheory_web.pdf)

<img width="880" alt="Captura de Pantalla 2022-10-12 a la(s) 6 30 02 p m" src="https://user-images.githubusercontent.com/2913773/195452032-336efd96-0254-4f17-856f-5a9a9860eb71.png">

Note that the Witness on the right should be called __WATCHER__

## Installation notes
* confirm your environment is set up for Python 3.10.4+
* confirm that you have installed libsodium 1.0.18+
   * for Mac I had to add a symlink for pysodium to discover the library:

```
brew install libsodium
sudo ln -s /opt/homebrew/Cellar/libsodium/1.0.18_1/lib/libsodium.dylib /usr/local/lib/libsodium.dylib
```
* install jq Json processor to prettify outputs (Mac: `brew install jq`)
* in my Mac dbs and keystrores are saved in `~/.keri`. To repeat tests it's useful to delete it periodically `rm -r ~/.keri` 


## Concepts and things we've learned
* witnesses and watchers can witness/watch several agents.
* gossip (based un UDP) between witnesses is not implemented yet in keripy. Controllers are responsible for propagating their key events to all their witnesses and then pass out all receipts from each witness to the other witnesses.
* the controller is also responsible for introducing witnesses to each other when a controller uses them together.
* Both agents and witnesses expose a CESR TCP port to stream KERI events (**TODO need to check if it's used by keripy agents**)
* Witness expose a CESR HTTP for CESR streaming over HTTP. (**TODO need to check if that's the one used by karipy agents**)
* Agents expose an HTTP OpenAPI for controllers (`http://localhost:{port}/swaggerui/index.html`)
* Witness in keripy are promiscuous, meaning that they will respond with signed receipts as long as they are defined in KEL.
* Agents expose Server Send Events interface. Currently it only notifies that a new message arrive at the mailbox. Controller are responsible to retrieve them and mark as read or deleted. 
* Witnesses expose a blind OOBI at path `/oobi`

## First step: Agent + Witness
The goal in this step is to reply a single agent with a single controller and verify that Key events are forwarded to the witness and signed receipts are received back. The following diagram shows the architecture:

<img width="740" alt="Captura de Pantalla 2022-10-17 a la(s) 10 35 57 a m" src="https://user-images.githubusercontent.com/2913773/196191216-62aba9c2-aac8-4e97-b5e1-5ac3d97809ef.png">

* Configure and start the witness
We can use the following `kli` command to launch three witnesses:
```
kli witness demo
```
We will use the first one with alias `wan` that exposes http port `5642`:
```
Witness wan : BBilc4-L3tFUnfM_wJr4S4OJanAv_VmF_dJNN6vkf2Ha
```

* Configure and start the agent
Create a configuration file `conf.json` with `iurl` from witness:
```
{
  "dt": "2022-01-20T12:57:59.823350+00:00",
  "iurls": [
    "http://127.0.0.1:5642/oobi/BBilc4-L3tFUnfM_wJr4S4OJanAv_VmF_dJNN6vkf2Ha/controller",
  ]
}
```
* Start the agent
```
kli agent start --insecure --tcp 5971 --admin-http-port 5972 --config-file /Users/rodo/Code/LosDemas/keripy/scripts/keri/cf/demo-witness-oobis.json 
```
Note that port 5972 is for HTTP Admin Open API. Open API can be also accessed by a Swagger UI at http://localhost:5972/swaggerui/index.html

* Generate a random 22 digit passcode for keystone
```
curl -s "http://localhost:5972/codes" -H "accept: */*" -H "Content-Type: application/json" | jq
{
  "passcode": "6jiSnnltcxQbxqiaQuLor"
}
```

* Create database and keystore
```
curl -s -X POST "http://localhost:5972/boot" -H "accept: */*" -H "Content-Type: application/json" -d "{\"name\":\"rootsagent\",\"passcode\":\"6jiSnnltcxQbxqiaQuLor\"}" | jq
{
  "name": "rootsagent",
  "msg": "Agent and keystore created"
}
```
* Unlock keystone
```
curl -s -X PUT "http://localhost:5972/boot" -H "accept: */*" -H "Content-Type: application/json" -d "{\"name\":\"rootsagent\",\"passcode\":\"6jiSnnltcxQbxqiaQuLor\"}"  | jq
{
  "name": "rootsagent",
  "msg": "Agent unlocked"
}
```
* Create an identifier
```
curl -s -X POST "http://localhost:5972/ids/Rooth" -H "accept: */*" -H "Content-Type: application/json" -d "{\"transferable\":true,\"wits\":[\"BBilc4-L3tFUnfM_wJr4S4OJanAv_VmF_dJNN6vkf2Ha\"],\"toad\":1,\"icount\":1,\"ncount\":1,\"isith\":1,\"nsith\":1}" | jq
{
  "v": "KERI10JSON000159_",
  "t": "icp",
  "d": "EDRc4HIqxKvCeafMxSMJM2tuQfkERkgtzUAAVLdk-bhj",
  "i": "EDRc4HIqxKvCeafMxSMJM2tuQfkERkgtzUAAVLdk-bhj",
  "s": "0",
  "kt": "1",
  "k": [
    "DNnrwNUFl070TGU8wlYSZZ0WZ-V5WbDqXnBv-HkXjQ4x"
  ],
  "nt": "1",
  "n": [
    "EJ2BHzcravgL1BfgEbNo8V181WNvKprybAkae4QSLaG1"
  ],
  "bt": "1",
  "b": [
    "BBilc4-L3tFUnfM_wJr4S4OJanAv_VmF_dJNN6vkf2Ha"
  ],
  "c": [],
  "a": []
}
```
* Get identifiers
```
curl -s -X GET "http://localhost:5972/ids" -H "accept: */*" |jq
[
  {
    "name": "Rooth",
    "prefix": "EDRc4HIqxKvCeafMxSMJM2tuQfkERkgtzUAAVLdk-bhj",
    "seq_no": 0,
    "isith": "1",
    "public_keys": [
      "DNnrwNUFl070TGU8wlYSZZ0WZ-V5WbDqXnBv-HkXjQ4x"
    ],
    "nsith": "1",
    "next_keys": [
      "EJ2BHzcravgL1BfgEbNo8V181WNvKprybAkae4QSLaG1"
    ],
    "toad": 1,
    "witnesses": [
      "BBilc4-L3tFUnfM_wJr4S4OJanAv_VmF_dJNN6vkf2Ha"
    ],
    "receipts": 1,
    "metadata": {}
  }
]
```
* Get the KEL where you can see the state and the inception event. Also note witness signature (why no receipts??)
```
curl -s "http://localhost:5972/keystate/EDRc4HIqxKvCeafMxSMJM2tuQfkERkgtzUAAVLdk-bhj" -H "accept: */*" |jq
{
  "pre": "EDRc4HIqxKvCeafMxSMJM2tuQfkERkgtzUAAVLdk-bhj",
  "state": {
    "v": "KERI10JSON0001e4_",
    "i": "EDRc4HIqxKvCeafMxSMJM2tuQfkERkgtzUAAVLdk-bhj",
    "s": "0",
    "p": "",
    "d": "EDRc4HIqxKvCeafMxSMJM2tuQfkERkgtzUAAVLdk-bhj",
    "f": "0",
    "dt": "2022-10-21T19:47:50.121024+00:00",
    "et": "icp",
    "kt": "1",
    "k": [
      "DNnrwNUFl070TGU8wlYSZZ0WZ-V5WbDqXnBv-HkXjQ4x"
    ],
    "nt": "1",
    "n": [
      "EJ2BHzcravgL1BfgEbNo8V181WNvKprybAkae4QSLaG1"
    ],
    "bt": "1",
    "b": [
      "BBilc4-L3tFUnfM_wJr4S4OJanAv_VmF_dJNN6vkf2Ha"
    ],
    "c": [],
    "ee": {
      "s": "0",
      "d": "EDRc4HIqxKvCeafMxSMJM2tuQfkERkgtzUAAVLdk-bhj",
      "br": [],
      "ba": []
    },
    "di": ""
  },
  "kel": [
    {
      "ked": {
        "v": "KERI10JSON000159_",
        "t": "icp",
        "d": "EDRc4HIqxKvCeafMxSMJM2tuQfkERkgtzUAAVLdk-bhj",
        "i": "EDRc4HIqxKvCeafMxSMJM2tuQfkERkgtzUAAVLdk-bhj",
        "s": "0",
        "kt": "1",
        "k": [
          "DNnrwNUFl070TGU8wlYSZZ0WZ-V5WbDqXnBv-HkXjQ4x"
        ],
        "nt": "1",
        "n": [
          "EJ2BHzcravgL1BfgEbNo8V181WNvKprybAkae4QSLaG1"
        ],
        "bt": "1",
        "b": [
          "BBilc4-L3tFUnfM_wJr4S4OJanAv_VmF_dJNN6vkf2Ha"
        ],
        "c": [],
        "a": []
      },
      "stored": true,
      "signatures": [
        {
          "index": 0,
          "signature": "AADazqIAI9qD9XbdrbdrhXt6exoB5wUe-GKjHFyjMpitaKKtX7tTyEtbodAVy2dne00yDneJxZSEy4amX5Aa5-cI"
        }
      ],
      "witness_signatures": [
        {
          "index": 0,
          "signature": "AAAN_Hpgev-dUfJzHhFT6qlKSvmllqCk5yhBYgOtC3_RcKB93o8Cyky6tjnohzBoW1Lfu__VRXFy_4mu2t3CmbQP"
        }
      ],
      "receipts": {},
      "timestamp": "2022-10-21T19:47:50.121024+00:00"
    }
  ]
}
```
* Perform an interaction event 
```
curl -s -X PUT "http://localhost:5972/ids/Rooth/ixn" -H "accept: */*" -H "Content-Type: application/json" -d "{\"data\":[{\"blah\":\"blah\"}]}"
{
  "v": "KERI10JSON0000da_",
  "t": "ixn",
  "d": "EEn4RErmFlmy92tSRp3BRR0gTgwSos3EVrsCQavXTlHv",
  "i": "EDRc4HIqxKvCeafMxSMJM2tuQfkERkgtzUAAVLdk-bhj",
  "s": "1",
  "p": "EDRc4HIqxKvCeafMxSMJM2tuQfkERkgtzUAAVLdk-bhj",
  "a": [
    {
      "blah": "blah"
    }
  ]
}
```
* Get the KEL where you can see the state and and two events
```
{
  "pre": "EDRc4HIqxKvCeafMxSMJM2tuQfkERkgtzUAAVLdk-bhj",
  "state": {
    "v": "KERI10JSON000210_",
    "i": "EDRc4HIqxKvCeafMxSMJM2tuQfkERkgtzUAAVLdk-bhj",
    "s": "1",
    "p": "EDRc4HIqxKvCeafMxSMJM2tuQfkERkgtzUAAVLdk-bhj",
    "d": "EEn4RErmFlmy92tSRp3BRR0gTgwSos3EVrsCQavXTlHv",
    "f": "1",
    "dt": "2022-10-21T20:16:24.314098+00:00",
    "et": "ixn",
    "kt": "1",
    "k": [
      "DNnrwNUFl070TGU8wlYSZZ0WZ-V5WbDqXnBv-HkXjQ4x"
    ],
    "nt": "1",
    "n": [
      "EJ2BHzcravgL1BfgEbNo8V181WNvKprybAkae4QSLaG1"
    ],
    "bt": "1",
    "b": [
      "BBilc4-L3tFUnfM_wJr4S4OJanAv_VmF_dJNN6vkf2Ha"
    ],
    "c": [],
    "ee": {
      "s": "0",
      "d": "EDRc4HIqxKvCeafMxSMJM2tuQfkERkgtzUAAVLdk-bhj",
      "br": [],
      "ba": []
    },
    "di": ""
  },
  "kel": [
    {
      "ked": {
        "v": "KERI10JSON000159_",
        "t": "icp",
        "d": "EDRc4HIqxKvCeafMxSMJM2tuQfkERkgtzUAAVLdk-bhj",
        "i": "EDRc4HIqxKvCeafMxSMJM2tuQfkERkgtzUAAVLdk-bhj",
        "s": "0",
        "kt": "1",
        "k": [
          "DNnrwNUFl070TGU8wlYSZZ0WZ-V5WbDqXnBv-HkXjQ4x"
        ],
        "nt": "1",
        "n": [
          "EJ2BHzcravgL1BfgEbNo8V181WNvKprybAkae4QSLaG1"
        ],
        "bt": "1",
        "b": [
          "BBilc4-L3tFUnfM_wJr4S4OJanAv_VmF_dJNN6vkf2Ha"
        ],
        "c": [],
        "a": []
      },
      "stored": true,
      "signatures": [
        {
          "index": 0,
          "signature": "AADazqIAI9qD9XbdrbdrhXt6exoB5wUe-GKjHFyjMpitaKKtX7tTyEtbodAVy2dne00yDneJxZSEy4amX5Aa5-cI"
        }
      ],
      "witness_signatures": [
        {
          "index": 0,
          "signature": "AAAN_Hpgev-dUfJzHhFT6qlKSvmllqCk5yhBYgOtC3_RcKB93o8Cyky6tjnohzBoW1Lfu__VRXFy_4mu2t3CmbQP"
        }
      ],
      "receipts": {},
      "timestamp": "2022-10-21T19:47:50.121024+00:00"
    },
    {
      "ked": {
        "v": "KERI10JSON0000da_",
        "t": "ixn",
        "d": "EEn4RErmFlmy92tSRp3BRR0gTgwSos3EVrsCQavXTlHv",
        "i": "EDRc4HIqxKvCeafMxSMJM2tuQfkERkgtzUAAVLdk-bhj",
        "s": "1",
        "p": "EDRc4HIqxKvCeafMxSMJM2tuQfkERkgtzUAAVLdk-bhj",
        "a": [
          {
            "blah": "blah"
          }
        ]
      },
      "stored": true,
      "signatures": [
        {
          "index": 0,
          "signature": "AAAk1_WP3LC1uz1HLksF8mLmU-Cvt4ciXk-RlIouzbyM19bpq3Amf8qYUdjNLgMXwIB-6AQ7uSyNMagOK9jxxDsK"
        }
      ],
      "witness_signatures": [
        {
          "index": 0,
          "signature": "AAA9Kmj8vLe05VgYCBHT8P4S9d1ok2qZO5t_ex5ldx9TxDZp2jqcyKOxjq-F8g8acYGb4FJAJWxRjRBncCGzh1gA"
        }
      ],
      "receipts": {},
      "timestamp": "2022-10-21T20:16:24.314098+00:00"
    }
  ]
}
```