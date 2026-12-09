# Changelog

What's new in each version of ChippyOS for the Heatbit Bitair.

## v1.0.3

ChippyOS v1.0.3 can be installed on Bitairs locked by Heatbit, which start only firmware Heatbit has signed, or firmware signed with a personal key for which they've left a slot open. The installer at [chippyos.com](https://chippyos.com) recognizes such a unit when it connects and adds a step: it automates the process of making that key of your own, in your browser and never sent anywhere, and writes the key's fingerprint to the unit. That step is permanent: the unit then starts any firmware signed by your personal key as well as Heatbit's, and no other key can ever be added. Keep your key file safe, with a copy somewhere else: a lost key cannot be recovered, and if you sell the unit, the buyer needs it. ChippyOS keeps a copy on the unit to sign its updates, which you can download from Settings with someone at the unit. Heatbit's original firmware is never changed, and Return to stock still brings it back. Our web installer tool can also automate signing another firmware file with your key, for you to install yourself. On a Bitair that isn't locked by Heatbit, ChippyOS works as before.

## v1.0.2

ChippyOS v1.0.2 completes the optimization we began in v1.0.1, with every write for the mining chip, the voltage regulator and the fan controller chosen and tested on the Bitair itself, and the clock settings tuned for each mode. Most notably, this provides further reduction of error rates in Overdrive mode. The chip's temperature now reads more accurately, about 2 °C higher than before, and the fan takeover and step-down points moved with it, so the unit still behaves as before. Any other remaining needless writes beyond what was already removed in v1.0.1 have now all been dropped. With no pool set, it now mines to default pools/addresses until you enter your own in Settings. These stay in your settings if you go back to v1.0.1, so enter your own before going back. Each pool now has a Coin setting, Bitcoin or Bitcoin Cash (more coming soon), so a Bitcoin Cash pool's payouts and addresses show as Bitcoin Cash. If you go back to v1.0.1, it shows a Bitcoin Cash pool as Bitcoin again and can't read a bitcoincash: worker, so turn that pool's coinbase check off before going back. This update also makes the unit safer and more robust: it stops if a temperature, current or power limit returns right after a mode is raised again, puts the fan controller's settings right at every start, saves settings at a pace that protects the flash from wear, and needs pools to offer at least 6 version-rolling bits, as pools do.

## v1.0.1

Initial public release.
