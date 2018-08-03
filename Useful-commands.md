Here are a bunch of useful commands that you might need in your travels

### Shared

| Name | Args| Description | Cheat? |
| --- | --- | --- | --- |
| jazz_clear_cache| | Clears your local cache of downloaded workshop maps. |No |
| clear_whiteboards | | Clears the waiting for players whiteboards of all drawings |No |
| jazz_call_bus | | Call the bus immediately, at the surface you're looking at. | Yes |
| jazz_missions_add | `amount` | Add a specific amount of progress to all currently accepted missions | Yes |
| jazz_missions_reset_all | | Reset ALL mission progress for EVERYBODY | Yes |

### Serverside
| Name | Args| Default | Description | Cheat? |
| --- | --- | --- | --- | --- |
| jazz_override_noclip | `0/1` | 1 | Whether or not Jazztronauts should modify default sandbox noclip | No |
| jazz_reset_progress | `confirm string` | - | Reset ALL progress, including newgame+ modes! |No |
| jazz_debug_browse | `workshopid` | - | Manually set the map browser to a specified workshopID |No |
| jazz_debug_checkmap | `0/1` | 1 | Allow Jazztronauts control over automatically changing the level, for story-based shenanigans |No |
| jazz_debug_snatch_allups | `0/1` | 0| Give everyone a fully upgraded prop snatcher. (Requires respawn) | No |
| jazz_include_external | `0/1` | 1| Include random maps from an external URL source. (URL Source is set in jazz_include_external_host) | No |
| jazz_include_localaddon| `0/1` | 0 | Include random maps from locally installed workshop addons | No |
| jazz_include_localmap | `0/1` | 0 | Include random maps from local maps folder (not in any workshop addons) | No |
| jazz_include_external_host | `url` | host.foohy.net/...| Specify the external source of random maps to pull from. File must plain-text, with each line being a valid workshopid to pull from. | No |
| jazz_total_shards | `count` | 100 | Number of shards required to unlock normal ending | Set Before Start |
| jazz_total_black_shards | `count` | 10 | Number of black shards required to unlock naughty ending | Set Before Start |
| jazz_debug_allow_gmspawn | `0/1` | 0| Allow unrestricted access to gm_spawn command. | No |
| jazz_money_shared | `0/1` | 1 | Whether or not money is a shared pot (default) or per-person with no sharing | No |
| jazz_wait_countdowntime | `seconds` | 15 | How long to wait once everybody is in the server before starting the map | No |
| jazz_wait_enable | `0/1` | 1 | Whether or not to enable the waiting for players whiteboard at all | No |
| jazz_wait_force | | - | Immediately stop waiting for players and start the game | No |



### Clientside
| Name | Args| Description | Cheat? |
| --- | --- | --- | --- |
| jazz_debug_hackerview | `0/1` | Enable debug drawing of the map I/O viewer | Yes |
| jazz_reset_seen | | Reset what items in the store have been 'seen' after being able to afford them (shows coin questmarker) |No |