# Patchee

A server-side coremod for GT:NH on Minecraft 1.7.10. It changes other mods while their classes load, so their jars stay untouched and a stock client joins with nothing installed.

The jar goes in `mods/` on the server. Every fix has its own switch in `config/patchee.cfg`, and they all ship on.

### Running the server

- [[Installing-On-Your-Server]]: where the jar goes, and what a good boot prints
- [[Configuration]]: the one config file
- [[Feature-List]]: every fix, and the switch that turns it off
- [[Troubleshooting]]: what a log line means and what to do about it
- [[Server-Staging]]: updating, and going back to the old jar

### Playing here

- [[Client-Is-Optional]]: what changes on your screen if you install it anyway
- [[Troubleshooting]]: tanks, smog, mattock speed

### Working on it

- [[Building-From-Source]]: JDK 25, and the two jars it produces
- [[Adding-A-Feature]]: what a feature has to do before it merges
- [[Testing]]: what each test layer proves
- [[Review-And-Merge]]: two reviewers, then a squash merge

### How it works

- [[How-The-Pipeline-Works]]: what runs at boot and in what order
- [[Bytecode-Transformers]]: the class-load patches, one by one
- [[Client-And-Server-Sides]]: which side does what
- [[Config-And-Toggles]]: how a key becomes a switch
- [[Self-Test]]: the check you can turn on
- [[GTNH-Gotchas]]: what 1.7.10 does differently

### Releases

- [[Releasing]]: the tag is the version
- [[CI-And-Workflows]]: what runs on a push
- [[Licences-And-Clean-Room]]: MIT, and no vendored mod source
