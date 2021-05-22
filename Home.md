In general this is an adaption from this guide [here](https://github.com/kwsch/SysBot.NET/wiki/Bot-Startup-Details).

#### Download

Get the SysBot.NET Build from here: https://github.com/FullLifeGames/SysBot.NET/releases/tag/v1.1.0

#### Installation

Since the rules are in the usual case shared by lan-play, I would recommend the usage of the USB-Botbase and connecting your Nintendo Switch to your PC.

You can find and installation tutorial on this [here](https://github.com/kwsch/SysBot.NET/wiki/Configuring-a-new-USB-Connection).

#### Usage

* Follow this guide for running SysBot.NET: https://github.com/kwsch/SysBot.NET/wiki/Bot-Startup-Details

* It is important here, that the cheats are disabled (e.g. pressing L when running the game).

* In SysBot.NET, it is important that you check your configuration and set values like the game language, to make it work accordingly.
    * Go to Hub
    * Go to FeatureToggle
    * Configure ConsoleLanguage

* Configure the Tournament settings
    * `CreateRulesOnStart` (Default: `False`)
       * Only set to `True` if no tournament exists and you want the bot to create a tournament
       * Only set to `False` if a tournament exists and you want the bot to share these rules
    * `CustomTimerValue` (Default: `20`)
       * The custom timer value which shall be used on tournament creation
    * `CustomRuleSet` (Default: `0`)
       * The custom ruleset which shall be used on tournament creation (look into the rules in you tournament creation screen and count the number it would need to go down)

* Add a bot (with USB-Botbase use the noted down [hub number](https://github.com/kwsch/SysBot.NET/wiki/Configuring-a-new-USB-Connection) to connect).

* Make sure that you are in the overworld before running the bot and either have a tournament created or plan the bot to created one

* Make sure lan-play is running

* Run the bot