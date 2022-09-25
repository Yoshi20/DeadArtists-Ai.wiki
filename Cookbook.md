# Contract

**Config to start the Minting Process (Whitelist):**
set cost for Whitelist NFTs
set maxMintWL

setPaused = false
setRevealed = true
setRoyalityInfo [1/2] = WalletAdressReceiver
setRoyalityInfo [2/2] = Royality (500 = 5%)
setMerkleRoot = 0xMERKLEROOT
setUriPrefix = ipfs://JSONCIDHERE/


**Config to start the Minting Process (Public):**
setOnlyWhitelisted = false
setCost = PublicMintPrice

**Preisberechnung**
1 ETH = 10^-18
0.05 = 5*10^-16
https://goerli.etherscan.io/unitconverter?wei=50000000000000000


