# Deprecation of `hass_functions`
Hi everyone,

To prepare for the addition of absolutely amazing features related to time-travel, worked on by @lifeisafractal, we are deprecating the direct use of `hass_functions` in favor of accessing them via `HassMocks`.

**If you have any issues with the deprecation, please comment on this thread 🙂**

## Quick migration guide:
- `hass_functions['listen_event']`  
   Replace with `XXXX`
- `hass_functions['listen_state']`  
   Replace with `XXXX`
- `hass_functions['now_is_between']`  
   Replace with `XXXX`
- `hass_functions['notify']`  
   Replace with `XXXX`
Etc . . . . . 