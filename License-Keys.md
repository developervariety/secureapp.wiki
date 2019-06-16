License keys are essentials to a **licensing** system. This automates the process of sales without having to manage a "hardware ID approved" list all the time. 

Although a license key could be generated for any application due to the fact it's open-sourced. **The license key STILL has to be verified and go thru a licensing server even if the client has figured your generation sequence.** Multiple failed attempts will blacklist the potential "blackhat" client for a predetermined period of time.

You could add more layers to prevent anyone from generating a license key, perhaps even moving the generator and verification to C++ and call it from there to prevent de-compiling from the .NET aspect.

License keys are short for those who may have their clients type out the license key manually. Encoded with **ZBase32** to prevent confusion between characters like zero (0) and o (O) etc. There are different tiers an administrator can grant along with different editions unlocking special features on their software.

### Tiers
* Bronze
* Silver
* Gold
* Platinum

### Editions
* Standard
* Professional
* Enterprise