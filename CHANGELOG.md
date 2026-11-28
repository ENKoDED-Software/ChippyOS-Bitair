# Changelog

What's new in each version of ChippyOS for the Heatbit Bitair.

## v1.0.2

ChippyOS v1.0.2 completes the optimization we began in v1.0.1, with every write for the mining chip, the voltage regulator and the fan controller chosen and tested on the Bitair itself, and the clock settings tuned for each mode. Most notably, this provides further reduction of error rates in Overdrive mode. The chip's temperature now reads more accurately, about 2 °C higher than before, and the fan takeover and step-down points moved with it, so the unit still behaves as before. Any other remaining needless writes beyond what was already removed in v1.0.1 have now all been dropped. With no pool set, it now mines to default pools/addresses until you enter your own in Settings. These stay in your settings if you go back to v1.0.1, so enter your own before going back. Each pool now has a Coin setting, Bitcoin or Bitcoin Cash (more coming soon), so a Bitcoin Cash pool's payouts and addresses show as Bitcoin Cash. If you go back to v1.0.1, it shows a Bitcoin Cash pool as Bitcoin again and can't read a bitcoincash: worker, so turn that pool's coinbase check off before going back. This update also makes the unit safer and more robust: it stops if a temperature, current or power limit returns right after a mode is raised again, puts the fan controller's settings right at every start, saves settings at a pace that protects the flash from wear, and needs pools to offer at least 6 version-rolling bits, as pools do.

## v1.0.1

Initial public release.
