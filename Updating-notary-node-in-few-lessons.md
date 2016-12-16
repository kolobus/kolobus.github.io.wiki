Work is on going. Lessons 0 (server setup), 2 (komodo), 3 (assetchains), 4 (iguana) and 5 (adding assets dpow) coming soon.

  1. Securing and updating server
  2. Updating bitcoin
  3. Updating main komodo instance
  4. Running assetchains instances
  5. Starting iguana
  6. Adding assetchains dPoW function to iguana

# Lesson 1: Securing and updating server

Soon.

# Lesson 2: Bitcoin

Assuming server was just updated to latest os software, re-checked for security and rebooted. Nothing from our set is running yet. But it was so before, so you had your very first steps in setting this up done and not newbie. We're only updating here.

First of all, run bitcoin using just `bitcoind &` and validate `bitcoin-cli getinfo`.

- You should have at least 0.01 BTC there for no worries. Ask @kolo or @pondsea if you have no funds near.

- You shoud have correctly imported privkey (bitcoin privkey, BTCwif, **not** BTCDwif or KMDwif), long time ago. Use `bitcoin-cli validateaddress 1YourAddress` with yor node's BTC address. Should be `ismine: true`.

- You should have your funds on node BTC address, not on random change address. Make `bitcoin-cli listunspent` and manually review unspent inputs. They should all be on your node address, otherwise iguana will not see those funds, regardless of balance, shown in getinfo. Change address happens when you've sent something to other address using directly `bitcoin-cli sendtoaddress` - in that case change (remaining balance of used input) always goes to new generated address (it's still yours).

- You should have a lot of inputs (verify by `bitcoin-cli listunspent`) of exaclty size 0.0001 BTC. That's inputs of exact size needed for notarize. If there is no - iguana will make splitfund (when starting it, few lessons ahead) for that, but this will require 30-60 minutes - iguana **will complain** about no BTC funds until that transaction gets mined in bitcoin blockchain.

- It's good idea to update bitcoin itself (once in a year or so :slightly_smiling_face:) and revew your bitcoin configuration. For example, I highly recommend having `bind=127.0.0.0` and `rpcbind=127.0.0.1` inside `bitcoin.conf` or you will have few terabytes of your banwidth gone to heliping other bitcoin nodes in wild world.

Did it? Ok, from now we can think your bitcoin is working as it should.

# Lesson 3: Updating main komodo instance

Soon.

# Lesson 4: Running assetchains instances

Soon.

# Lesson 5: Starting iguana

Soon.

# Lesson 5: Adding assetchains dPoW function to iguana

Run `./dpowassets` inside komodo/src folder :)