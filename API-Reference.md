# Index
* Python
    * Modules
        * Cardano
            * Base
            * Utils
        * IoT
        * Utils
    * Tests

***
__Version: 0.1a (Still on development). This version follows the latest stable version from **main** branch.__

# Cardano
This modules provide the basis for interacting with Cardano trough `cardano-cli` interface, for more information about this cardano component refer to its original [documentation](https://testnets.cardano.org/en/testnets/cardano/resources/cli-references/).
## Base
Contains the main and auxiliary classes for the module. Encapsulates the definitions trough a business logic and does not follow any specific design pattern. The current classes are as follows:

### _class_     **cardano**.Node(config_path=CARDANO_CONFIGS)
Class for Node object. Contains all the basic functions for interactions with cardano-cli excluding those competent to Wallet.
Its initialization requires the presence of the configuration file specified as the argument.

**Attributes**

This attributes are indirectly initialized trough the information from `cardano_config.json` file and shouldn't be modified.
* _Node_.CARDANO\_NETWORK\_MAGIC : Network unique identifier
* _Node_.CARDANO\_CLI\_PATH
* _Node_.CARDANO_NETWORK
* _Node_.TRANSACTION\_PATH\_FILE
* _Node_.KEYS\_FILE\_PATH
* _Node_.URL
