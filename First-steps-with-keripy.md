Our ultimate goal can be described with the following figure from Sam Smith's paper [Universal Identifier Theory](https://github.com/SmithSamuelM/Papers/blob/master/whitepapers/IdentifierTheory_web.pdf)

<img width="880" alt="Captura de Pantalla 2022-10-12 a la(s) 6 30 02 p m" src="https://user-images.githubusercontent.com/2913773/195452032-336efd96-0254-4f17-856f-5a9a9860eb71.png">


This page documents our initial journey with [keripy](https://github.com/WebOfTrust/keripy).

## Installation notes
* confirm your environment is set up for Python 3.10.4+
* confirm that you have installed libsodium 1.0.18+
   * for Mac I had to add a symlink for pysodium to discover the library:

```
brew install libsodium
sudo ln -s /opt/homebrew/Cellar/libsodium/1.0.18_1/lib/libsodium.dylib /usr/local/lib/libsodium.dylib
```
* install jq Json processor to prettify outputs (Mac: `brew install jq`)

## Agent + Witness


