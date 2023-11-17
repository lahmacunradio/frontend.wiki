The frontend app implements several mechanisms to gather metadata of a running show (title, subtitle, cover picture) so that the radio player can be rendered. Each mechanism uses a different data source and there is an order in which these sources are probed (the next source will be tried if the previous one is not available). 

These sources are as follows (in the order of their use): 

1. Streaming server (Azuracast): Via the `nowplaying`.
1. CMS (headless Wordpress): custom daily schedules via Wordpress API. 
1. Archive server (arcsi): Based on current time (CET) and show list from arcsi (see also [Displaying relayed streams](https://github.com/lahmacunradio/frontend/wiki/Displaying-relayed-streams) wiki). 

The implementation of strategies 1 and 3 can be found mainly in [RadioPlayer.vue](https://github.com/lahmacunradio/frontend/blob/main/app/components/RadioPlayer.vue)'s `checkNowPlaying()` function.

**Disclaimer**: the CMS-based strategy may not be fully integrated across the player and the schedule views (home and subpage). 