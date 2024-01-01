# Configuration

## How to configure the plugin

  1. Go into your server "plugins" directory
  2. Open the FOLDER titled "AntiAdmin"
  3. Open the [config.yml](https://github.com/ItsMitlit/AntiAdmin/blob/main/config.yml) file
  4. Read through the values and descriptions to decide what you want to change. (More information below)

## Configuration Information
_Option:Description:Value_

### Webhooks

`discord_webhook_url` - This is where you paste the discord webhook you want alerts to be sent. `url`

`use_embeds` - Whether or not to use the discord embed feature instead of plain text. `true/false`

### Prefixes

`plugin_prefix` - The prefix you want to appear in front of plugin messages. `text`

`discord_prefix` - The prefix for discord **plain text** alerts. `text`

### Features
_Warning: Disabling these will lower your server score_

`enable_op_list` - Whether or not you want players to be able to view server operators. `true/false`

### Announcements
_Warning: Disabling these will lower your server score in `v1.0.7 & up`_

`play_sound` - Whether or not you want the sound to play when a blocked command is used. `true/false`

### Integrations
_Warning: Disabling these will lower your server score_

`luckperms` - Whether or not you want the luckperms integration to be active. `true/false`