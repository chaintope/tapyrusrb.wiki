tapyrusrb support Tapyrus Script and interpreter.

# Tapyrus::Script

Tapyrus Script is represented by `Tapyrus::Script` class.

## Create Script instance

Script instances can be constructed in various ways.

```ruby
# load from bynary.
script = Tapyrus::Script.parse_from_payload('76a91446c2fbfbecc99a63148fa076de58cf29b0bcf0b088ac'.htb)

# load from string.
script = Tapyrus::Script.from_string('OP_DUP OP_HASH160 46c2fbfbecc99a63148fa076de58cf29b0bcf0b0 OP_EQUALVERIFY OP_CHECKSIG')

# create using opcode
include Tapyrus::Opcodes
script = Tapyrus::Script.new << OP_DUP << OP_HASH160 << '46c2fbfbecc99a63148fa076de58cf29b0bcf0b0' << OP_EQUALVERIFY << OP_CHECKSIG
```

## Eval script

Script can be evaluated with the `Bitcoin::Script#run` method. it returns true if the Script evaluation is successful, false otherwise.

```ruby
script = Tapyrus::Script.from_string('6 1 OP_ADD 7 OP_EQUAL')
script.run
=> true
```

This is a simple script execution and the actual evaluation is executed by `Bitcoin::ScriptInterpreter`.

## Utility

`Tapyrus::Script` has some utility method for handling frequently used scripts.

```ruby
# create P2PKH script.
script = Tapyrus::Script.to_p2pkh('46c2fbfbecc99a63148fa076de58cf29b0bcf0b0')

# create P2SH script with the current script as the redeem script.
p2sh = script.to_ps2sh

# create multisig script.
k1 = '021525ca2c0cbd42de7e4f5793c79887fbc8b136b5fe98b279581ef6959307f9e9'
k2 = '032ad705d98318241852ba9394a90e85f6afc8f7b5f445675040318a9d9ea29e35'
script = Tapyrus::Script.to_p2sh_multisig_script(1, [k1, k2])
```

There are any other useful methods.

# Tapyrus::ScriptInterpreter

`Tapyrus::ScriptInterpreter` is a script interpreter that is also used when validating transactions, allowing more detailed script evaluation with flags.

```ruby
script_pubkey = Tapyrus::Script.to_p2pkh('46c2fbfbecc99a63148fa076de58cf29b0bcf0b0')
script_sig = Tapyrus::Script.new << <sig> << <pubkey>

tx_checker = Tapyrus::TxChecker.new(tx: <Tapyrus::Tx instance>, input_index: 0)
interpreter = Tapyrus::ScriptInterpreter.new(flags: Tapyrus::STANDARD_SCRIPT_VERIFY_FLAGS, checker: tx_checker)
interpreter.verify_script(script_sig, script_pubkey)
# if success return true, otherwise false
```
