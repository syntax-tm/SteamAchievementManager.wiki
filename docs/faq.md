# FAQ

## What is an App or App ID?

> An Application (or App) is the main representation of a product on Steam. An App generally has its own store page, it's own Community Hub, and is what appears in customers' libraries. Each App is represented by a unique ID called an App ID - that you'll see referenced throughout this documentation and used with the Steamworks API and Steamworks Web API. Generally a single product will not span multiple Applications. ([source](https://partner.steamgames.com/doc/store/application))

## Why does SAM let people cheat achievements?

Some games have achievements that are no longer reasonably or actually attainable. While SAM _can_ be used to abuse the achievement system, it also lets people who do care about achievements unlock achievements that would otherwise be impossible. One common example is achievements requiring you to play multiplayer on a game that no longer has any active players, or even dedicated servers. **SAM** is a potential solution for a game's poorly designed achievements.

## Where are my settings saved to?

By default, **SAM** stores your user settings in `%LOCALAPPDATA%\SAM` (`C:\Users\<username>\AppData\Local\SAM`). Inside are additional directories and/or files depnding on what you has been saved, cached, etc.

```graphql
.
├── .github\                 # GitHub actions and workflows
│   ├── build.yml            # build workflow
│   └── create_release.yml   # release workflow
├── docs\                    # SAM documentation
│   ├── build.md             # build instructions
│   ├── faq.md               # frequently asked questions
│   └── troubleshooting.md   # troubleshooting tips
├── resources\
│   ├── logo\                # logo images
│   └── screenshots\         # sample screenshots
└── src\
    ├── SAM\                 # SAM application project
    ├── SAM.API\             # SAM.API project
    ├── SAM.Core\            # SAM.Core project
    ├── SAM.Manager\         # SAM.Manager application project
    ├── SAM.UnitTests\       # unit test project
    └── SAM.sln              # solution file
```
