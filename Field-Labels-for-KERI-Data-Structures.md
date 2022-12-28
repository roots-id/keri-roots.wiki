See also: [KERI Message and Seal Formats(]https://hackmd.io/@SamuelMSmith/Sy_g84sDK)

Table from [ietf-keri](https://weboftrust.github.io/ietf-keri/draft-ssmith-keri.html#section-5.1)

Label | Title | Description | Notes
-- | -- | -- | --
v | Version String |   |  
i | Identifier Prefix (AID) |   |  
s | Sequence Number |   |  
t | Message Type |   |  
te | Last received Event Message Type in a Key State Notice |   |  
d | Event SAID |   |  
p | Prior Event SAID |   |  
kt | Keys Signing Threshold |   |  
k | List of Signing Keys (ordered key set) |   |  
nt | Next Keys Signing Threshold |   |  
n | List of Next Key Digests (ordered key digest set) |   |  
bt | Backer Threshold |   |  
b | List of Backers (ordered backer set of AIDs) |   |  
br | List of Backers to Remove (ordered backer set of AIDS) |   |  
ba | List of Backers to Add (ordered backer set of AIDs) |   |  
c | List of Configuration Traits/Modes |   |  
a | List of Anchors (seals) |   |  
di | Delegator Identifier Prefix (AID) |   |  
rd | Merkle Tree Root Digest (SAID) |   |  
ee | Last Establishment Event Map |   |  
vn | Version Number ("major.minor")

