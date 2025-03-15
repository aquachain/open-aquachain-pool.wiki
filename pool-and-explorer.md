### pool + explorer

basically, it can be done but one important restriction to not forget!

either, run chain with `-nolocals` flag and pay tx fees for payouts (thereby relaying your payout txs and all that comes with doing that)

**Or, to do it...** run the public-rpc traffic through (another) proxy that either strips out the `sendRawTransaction` method or decodes the signed tx and checks the gas price meets some minimum amount before sending to the real rpc