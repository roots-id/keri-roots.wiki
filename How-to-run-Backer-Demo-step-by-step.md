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
{
  "name": "rootsagent",
  "msg": "Agent and keystore created"
}
{
  "name": "rootsagent",
  "msg": "Agent unlocked"
}
{
  "v": "KERI10JSON0001ce_",
  "t": "icp",
  "d": "EIbhhedz0XN5s-u1Es34dg4DmCmsgOTosq5G_dm9Aznb",
  "i": "EIbhhedz0XN5s-u1Es34dg4DmCmsgOTosq5G_dm9Aznb",
  "s": "0",
  "kt": "1",
  "k": [
    "DOETL1d8N3Xu2Xv5ZiLVidu1CNsQn5T-yivsCYGTWROC"
  ],
  "nt": "1",
  "n": [
    "EGOXUtS5PwIyXx0jicLnzFz1pCmBllojJymuuqoWB-Ua"
  ],
  "bt": "1",
  "b": [
    "BEhslGw5v-AMNL1Lc0xuMUWR549gKB2t3exzqm62DxGi"
  ],
  "c": [],
  "a": [
    {
      "ca": "addr_test1qzd3hs47y0qvazxes2lhlxcpqyj9wp3c39077xx0hrcly38k4t4207xwh58c8tjqw5zqwpay0usqug0a7dnmvmmpva9s32u7ua"
    }
  ]
}
{
  "v": "KERI10JSON0001e6_",
  "t": "rot",
  "d": "EHjVLxTgN2emAsflMS9Y6ChvlWIDj81_0aoatte4PqFP",
  "i": "EIbhhedz0XN5s-u1Es34dg4DmCmsgOTosq5G_dm9Aznb",
  "s": "1",
  "p": "EIbhhedz0XN5s-u1Es34dg4DmCmsgOTosq5G_dm9Aznb",
  "kt": "1",
  "k": [
    "DO_zUNFJvF-wIkRmWBCR99hQRZNFtJYM_DWDgPcYn6Qk"
  ],
  "nt": "1",
  "n": [
    "EA36Az6Uo2B0zzwnEsKB-DZq6fDoSMhdo4NCT_N6gjsW"
  ],
  "bt": "1",
  "br": [],
  "ba": [],
  "a": [
    {
      "ca": "addr_test1qzd3hs47y0qvazxes2lhlxcpqyj9wp3c39077xx0hrcly38k4t4207xwh58c8tjqw5zqwpay0usqug0a7dnmvmmpva9s32u7ua"
    },
    {
      "blah": "blah0"
    }
  ]
}
{
  "v": "KERI10JSON000151_",
  "t": "ixn",
  "d": "EF8Gj1T99jA4HxtPQmZjkthsf-V2D2IywnGMUPEA8V83",
  "i": "EIbhhedz0XN5s-u1Es34dg4DmCmsgOTosq5G_dm9Aznb",
  "s": "2",
  "p": "EHjVLxTgN2emAsflMS9Y6ChvlWIDj81_0aoatte4PqFP",
  "a": [
    {
      "ca": "addr_test1qzd3hs47y0qvazxes2lhlxcpqyj9wp3c39077xx0hrcly38k4t4207xwh58c8tjqw5zqwpay0usqug0a7dnmvmmpva9s32u7ua"
    },
    {
      "blah": "blah1"
    }
  ]
}
{
  "v": "KERI10JSON0001e6_",
  "t": "rot",
  "d": "EI90rwQjr1OGRWGBSvUMqtQk1jNmWOhZpwCDb5jLeV3t",
  "i": "EIbhhedz0XN5s-u1Es34dg4DmCmsgOTosq5G_dm9Aznb",
  "s": "3",
  "p": "EF8Gj1T99jA4HxtPQmZjkthsf-V2D2IywnGMUPEA8V83",
  "kt": "1",
  "k": [
    "DIt_hTUmJnJVDDJWkqmxSx4L8rToJTGorDOBCc6q_aM3"
  ],
  "nt": "1",
  "n": [
    "EF9SqGdf99X9UAy8ttX-xZ3jpkL4GYrrcCfZCvN_yD97"
  ],
  "bt": "1",
  "br": [],
  "ba": [],
  "a": [
    {
      "ca": "addr_test1qzd3hs47y0qvazxes2lhlxcpqyj9wp3c39077xx0hrcly38k4t4207xwh58c8tjqw5zqwpay0usqug0a7dnmvmmpva9s32u7ua"
    },
    {
      "blah": "blah2"
    }
  ]
}
{
  "v": "KERI10JSON0001e6_",
  "t": "rot",
  "d": "EJz6FCmYvNR6KJqPj1osY4_FkrQ8HbtlMnDS4Zqdit5S",
  "i": "EIbhhedz0XN5s-u1Es34dg4DmCmsgOTosq5G_dm9Aznb",
  "s": "4",
  "p": "EI90rwQjr1OGRWGBSvUMqtQk1jNmWOhZpwCDb5jLeV3t",
  "kt": "1",
  "k": [
    "DEPdMuEYSEIFk2kk8DA2NNnuIltwNwpvS6EB6KgI_Rd7"
  ],
  "nt": "1",
  "n": [
    "EFcvNs35P-QD-Iyx4j_fIvczvz2oAWCJTPIDr-aue6iE"
  ],
  "bt": "1",
  "br": [],
  "ba": [],
  "a": [
    {
      "ca": "addr_test1qzd3hs47y0qvazxes2lhlxcpqyj9wp3c39077xx0hrcly38k4t4207xwh58c8tjqw5zqwpay0usqug0a7dnmvmmpva9s32u7ua"
    },
    {
      "blah": "blah3"
    }
  ]
}
```
Note the following:
- the inception event (`icp`) includes the Backer Cardano address in the data part of the event: 
```
  "a": [
    {
      "ca": "addr_test1qzd3hs47y0qvazxes2lhlxcpqyj9wp3c39077xx0hrcly38k4t4207xwh58c8tjqw5zqwpay0usqug0a7dnmvmmpva9s32u7ua"
    }
  ]
```

## STEP 4: Check Key Event Log on Cardano Blockchain
- open a new termina window
- execute ` python check_cardano.py addr_test1qzd3hs47y0qvazxes2lhlxcpqyj9wp3c39077xx0hrcly38k4t4207xwh58c8tjqw5zqwpay0usqug0a7dnmvmmpva9s32u7ua`
`check_cardano` script only depends on blockfrost library that we use to interact with the blockchain to show that any validator can just retrieve the KEL from the blockchain with no dependency to backer or witnesses. After executing the script you'll the the metadata that was minted in Cardano Blockchain that matches the KEL produced by the agent:
```
SeqNo: 0 - Fees: 0.201493 ADA
{'ked': {'a': [{'ca': ['addr_test1qzd3hs47y0qvazxes2lhlxcpqyj9wp3c39077xx0hrcly38k4t4207',
                       'xwh58c8tjqw5zqwpay0usqug0a7dnmvmmpva9s32u7ua']}],
         'b': ['BEhslGw5v-AMNL1Lc0xuMUWR549gKB2t3exzqm62DxGi'],
         'c': [],
         'd': 'EIbhhedz0XN5s-u1Es34dg4DmCmsgOTosq5G_dm9Aznb',
         'i': 'EIbhhedz0XN5s-u1Es34dg4DmCmsgOTosq5G_dm9Aznb',
         'k': ['DOETL1d8N3Xu2Xv5ZiLVidu1CNsQn5T-yivsCYGTWROC'],
         'n': ['EGOXUtS5PwIyXx0jicLnzFz1pCmBllojJymuuqoWB-Ua'],
         's': '0',
         't': 'icp',
         'v': 'KERI10JSON0001ce_',
         'bt': '1',
         'kt': '1',
         'nt': '1'},
 'witnesses': ['BEhslGw5v-AMNL1Lc0xuMUWR549gKB2t3exzqm62DxGi'],
 'signatures': [{'index': 0,
                 'signature': ['AACmC0gMS_FQU7c1hlypWDQFDf6BBLMrKFO9NcmY2v1_',
                               'NzSTE1C_JOJcpFAQcPMr-9Eni3fleJIeDVe3-ktwHjUE']}],
 'witness_signatures': [{'index': 0,
                         'signature': ['AAAfbuYgPvWTJqS-34eJNq-c6CVSI9YhyQtwy2BL9Kto',
                                       'VLh0o9uQlxus8B00LQzRJWyA5-SyAhlSdWzZoS2Fd9sP']}]}
----------------------------------------------------------------------------
SeqNo: 1 - Fees: 0.202197 ADA
{'ked': {'a': [{'ca': ['addr_test1qzd3hs47y0qvazxes2lhlxcpqyj9wp3c39077xx0hrcly38k4t4207',
                       'xwh58c8tjqw5zqwpay0usqug0a7dnmvmmpva9s32u7ua']},
               {'blah': 'blah0'}],
         'd': 'EHjVLxTgN2emAsflMS9Y6ChvlWIDj81_0aoatte4PqFP',
         'i': 'EIbhhedz0XN5s-u1Es34dg4DmCmsgOTosq5G_dm9Aznb',
         'k': ['DO_zUNFJvF-wIkRmWBCR99hQRZNFtJYM_DWDgPcYn6Qk'],
         'n': ['EA36Az6Uo2B0zzwnEsKB-DZq6fDoSMhdo4NCT_N6gjsW'],
         'p': 'EIbhhedz0XN5s-u1Es34dg4DmCmsgOTosq5G_dm9Aznb',
         's': '1',
         't': 'rot',
         'v': 'KERI10JSON0001e6_',
         'ba': [],
         'br': [],
         'bt': '1',
         'kt': '1',
         'nt': '1'},
 'witnesses': ['BEhslGw5v-AMNL1Lc0xuMUWR549gKB2t3exzqm62DxGi'],
 'signatures': [{'index': 0,
                 'signature': ['AAAziDzwpxMxcHo8jkwVaelamuMs_l6QTP279ZRuQqGh',
                               'gflL7qRQrKxslPdAE9COWxdx040tHFOr9Pd-h9hhZ3MP']}],
 'witness_signatures': [{'index': 0,
                         'signature': ['AABTBRArPrz0tLx-Cz-Rq82NvYGzhJIj4uW_oVe-Woic',
                                       '4DWXkOuct2N11r70a4wus_WPEOBLQNZOKj505WpBszoM']}]}
----------------------------------------------------------------------------
SeqNo: 2 - Fees: 0.198017 ADA
{'ked': {'a': [{'ca': ['addr_test1qzd3hs47y0qvazxes2lhlxcpqyj9wp3c39077xx0hrcly38k4t4207',
                       'xwh58c8tjqw5zqwpay0usqug0a7dnmvmmpva9s32u7ua']},
               {'blah': 'blah1'}],
         'd': 'EF8Gj1T99jA4HxtPQmZjkthsf-V2D2IywnGMUPEA8V83',
         'i': 'EIbhhedz0XN5s-u1Es34dg4DmCmsgOTosq5G_dm9Aznb',
         'p': 'EHjVLxTgN2emAsflMS9Y6ChvlWIDj81_0aoatte4PqFP',
         's': '2',
         't': 'ixn',
         'v': 'KERI10JSON000151_'},
 'witnesses': [],
 'signatures': [{'index': 0,
                 'signature': ['AACmb1mGw7PEb9NeWqPbNi3ySngTnv5B-Zp8BbqLpRRb',
                               'KPYKuw4Q89fhbMxeXClTAjE_AUdTH6wG5-oj47IykhQO']}],
 'witness_signatures': [{'index': 0,
                         'signature': ['AABGxuT34AdPY_PjNJ7bNUYw6sGiKUItry2g92QJD1Dx',
                                       'BpzKzr4uRrPK3rjrq2x54rprIMnq31u3r4zFvggTDAQA']}]}
----------------------------------------------------------------------------
SeqNo: 3 - Fees: 0.203781 ADA
{'ked': {'a': [{'ca': ['addr_test1qzd3hs47y0qvazxes2lhlxcpqyj9wp3c39077xx0hrcly38k4t4207',
                       'xwh58c8tjqw5zqwpay0usqug0a7dnmvmmpva9s32u7ua']},
               {'blah': 'blah2'}],
         'd': 'EI90rwQjr1OGRWGBSvUMqtQk1jNmWOhZpwCDb5jLeV3t',
         'i': 'EIbhhedz0XN5s-u1Es34dg4DmCmsgOTosq5G_dm9Aznb',
         'k': ['DIt_hTUmJnJVDDJWkqmxSx4L8rToJTGorDOBCc6q_aM3'],
         'n': ['EF9SqGdf99X9UAy8ttX-xZ3jpkL4GYrrcCfZCvN_yD97'],
         'p': 'EF8Gj1T99jA4HxtPQmZjkthsf-V2D2IywnGMUPEA8V83',
         's': '3',
         't': 'rot',
         'v': 'KERI10JSON0001e6_',
         'ba': [],
         'br': [],
         'bt': '1',
         'kt': '1',
         'nt': '1'},
 'witnesses': ['BEhslGw5v-AMNL1Lc0xuMUWR549gKB2t3exzqm62DxGi'],
 'signatures': [{'index': 0,
                 'signature': ['AAAAHXtx3I22QQDMsOQyJ5QwuamFaAMwx0PpWzGCNt3p',
                               'N7vNnQ9Zzj42zf9ru1Fq0os7JS0OwkxZzCTrGcRqtasP']}],
 'witness_signatures': [{'index': 0,
                         'signature': ['AACwi1H3rTj-0qvlBZYL-ZFLnUG0-9rpKDvoGmIxS7zB',
                                       '8Egxi6H4_Dv4nG5MalAhq4EDklELeJMCbdEYWcQAM1QB']}]}
----------------------------------------------------------------------------
SeqNo: 4 - Fees: 0.202197 ADA
{'ked': {'a': [{'ca': ['addr_test1qzd3hs47y0qvazxes2lhlxcpqyj9wp3c39077xx0hrcly38k4t4207',
                       'xwh58c8tjqw5zqwpay0usqug0a7dnmvmmpva9s32u7ua']},
               {'blah': 'blah3'}],
         'd': 'EJz6FCmYvNR6KJqPj1osY4_FkrQ8HbtlMnDS4Zqdit5S',
         'i': 'EIbhhedz0XN5s-u1Es34dg4DmCmsgOTosq5G_dm9Aznb',
         'k': ['DEPdMuEYSEIFk2kk8DA2NNnuIltwNwpvS6EB6KgI_Rd7'],
         'n': ['EFcvNs35P-QD-Iyx4j_fIvczvz2oAWCJTPIDr-aue6iE'],
         'p': 'EI90rwQjr1OGRWGBSvUMqtQk1jNmWOhZpwCDb5jLeV3t',
         's': '4',
         't': 'rot',
         'v': 'KERI10JSON0001e6_',
         'ba': [],
         'br': [],
         'bt': '1',
         'kt': '1',
         'nt': '1'},
 'witnesses': ['BEhslGw5v-AMNL1Lc0xuMUWR549gKB2t3exzqm62DxGi'],
 'signatures': [{'index': 0,
                 'signature': ['AAAL8EvC21fE6vJ0E15IYKRL7O8YPDnWS-xMNIeuvmSd',
                               'p6mCIw-I-XIp-_wBQ_lpr_2LMverum7RZBx0FjIZfmcH']}],
 'witness_signatures': [{'index': 0,
                         'signature': ['AACCW3iSxtsqRoTuVeQ4bZZSTH9brjfsJkeSLP63mcui',
                                       'kYCwojhJ6dmm20JqoVTX8KJYcBBtwp1thb3qLKojVLYP']}]}
----------------------------------------------------------------------------
```
Note the following:
- since the metadata published into Cardano blockchain can not have fields with more that 64 characters, we had to convert some string to an array of shorter strings
- we display the Fees that each transaction costs, that ara around 0.20 ADA ~ less that 10 cents of US dollar at current market price 

