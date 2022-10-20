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


* Configure and start the agent


