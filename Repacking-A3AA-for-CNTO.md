Freghar's arma-additions (A3AA) can be downloaded from Steam using ie. https://steamworkshopdownloader.io/, passing https://steamcommunity.com/sharedfiles/filedetails/?id=1470700937 to it as URL to download.

CNTO Arma3Sync repo maintainer needs to follow these steps to adapt and repack A3AA for CNTO:

1. Go into the addons folder
1. Remove ai.pbo
1. Move force_video_settings from optionals to addons
1. Go to addons\force_video_settings, rename $PBOPREFIX$ to $PREFIX$
1. Go back one level (to addons)
1. Pack force_video_settings using PBO Manager, remove force_video_settings folder