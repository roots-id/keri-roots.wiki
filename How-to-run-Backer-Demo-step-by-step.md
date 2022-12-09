## STEP 1: Installation
Follow installation notes [here](https://github.com/WebOfTrust/keripy/blob/development/README.md) and [here](https://github.com/roots-id/keri-roots/wiki/First-steps-with-keripy)

## STEP 2: Running the Backer
- Move to the folder where RootsID scripts are located: [/keripy/scripts/demo/roots/](https://github.com/roots-id/keri-roots/tree/main/keripy/scripts/demo/roots)
- execute `./start_backer.sh`. Note that the script pass the parameter `--ledger cardano' to `kli witness start`
```
KERI Keystore created at: /Users/rodo/.keri/ks/witroot
KERI Database created at: /Users/rodo/.keri/db/witroot
KERI Credential Store created at: /Users/rodo/.keri/reg/witroot
Prefix  BEhslGw5v-AMNL1Lc0xuMUWR549gKB2t3exzqm62DxGi
        Public key 1:  BEhslGw5v-AMNL1Lc0xuMUWR549gKB2t3exzqm62DxGi

ROOTSLOG Cardaning started
Funding address: addr_test1qrfg46l7mxs63uz50ewxs95yj39neun0pkv0sqnz63k7zc0qx26nw8s8a0q0qs2wkt9h5a597nj9g3pvqyc6vwq5788qce4888
Funding balance: 5893.109827 ADA
Address funded
Cardano Backer Address: addr_test1qzd3hs47y0qvazxes2lhlxcpqyj9wp3c39077xx0hrcly38k4t4207xwh58c8tjqw5zqwpay0usqug0a7dnmvmmpva9s32u7ua
Address balance: 100.0 ADA
Witness witroot : BEhslGw5v-AMNL1Lc0xuMUWR549gKB2t3exzqm62DxGi
```
We have just started a Backer at port 5666, incepted as non transferable, with AID `BEhslGw5v-AMNL1Lc0xuMUWR549gKB2t3exzqm62DxGi` and a Cardano Address was created `addr_test1qzd3hs47y0qvazxes2lhlxcpqyj9wp3c39077xx0hrcly38k4t4207xwh58c8tjqw5zqwpay0usqug0a7dnmvmmpva9s32u7ua`
Also, in order for the Backer to submit operations to the Cardano Blockchain, we transfer 100 test ADA from our funded address to the backer address, showing a balance of 100.0 ADA. 
Note the following:
- We are using Blockfrost API to interact with Cardano Blockchain
- We are using the testate called Preview with test ADA
- After submitting transactions we need to wait for the block production (every 20 secs) and get other blocks confirmed afterward as a safeguard

## STEP 3: Start an agent
- open a new terminal window
- execute script `./start_agent.sh`
```
******* Starting agent listening: http/5972, tcp/5971 .******
```
A new agent was started at those ports.

## STEP 4: Run DEMO script
- open a new terminal window
- execute demo passing backer AID and Cardano address: `./backer_demo.sh BEhslGw5v-AMNL1Lc0xuMUWR549gKB2t3exzqm62DxGi addr_test1qzd3hs47y0qvazxes2lhlxcpqyj9wp3c39077xx0hrcly38k4t4207xwh58c8tjqw5zqwpay0usqug0a7dnmvmmpva9s32u7ua`
You'll see the inception event and several rotation and interaction events every 60 seconds:
```

```

