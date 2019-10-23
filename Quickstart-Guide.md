This guide assumes a clean install of Kodi v18 Leia. The end result of following
the steps below is OpenMeta paired with FoxyStreams, with library content being
selected based on collections in Trakt.

Requirements
============

 * Network connected device running Kodi v18.
 * Premium account on [https://real-debrid.com/](Real-Debrid) or
   [https://www.premiumize.me/](Premiumize.me).
 * Free or VIP account on [https://trakt.tv/](Trakt).
 * ~10 minutes of time.


Install Repos
=============

 1. Settings/cog icon.
 2. File manager.
 3. Add source
    1. Select `<None>`.
    2. Enter `https://a4k-openproject.github.io/`
    3. Enter a unique name, e.g. `a4k`
    4. OK
 4. Add source
    1. Select `<None>`.
    2. Enter `https://ruinernin.github.io/kodi/`
    3. Enter a unique name, e.g. `foxy`
    4. OK
 5. Back up to settings.
 6. Add-ons.
 7. Install from zip file, a message about unkown sources appears.
    1. Settings.
    2. Enable `Unknown sources` switch. Read the message and decide action.
    3. Back up, select Install from zip file again.
 8. Install the repo from the first source you added (e.g. `a4k`).
 9. Install the _non `-dev`_ repo from the second source added (e.g. `foxy`).


Install OpenMeta
================

 1.  Go to settings and addons as before.
 2.  Install from repository.
 3.  Addons4Kodi repository.
 4.  Video add-ons.
 5.  OpenMeta.
 6.  Install.
 7.  After installation has completed select OpenMeta again.
 8.  Configure.
 9.  Trakt.
 10. Authenticate Trakt, follow instructions.
 11. Enable sync of collections to Kodi.
 12. OK.

Install FoxyStreams
===================

 1. Back to install addons and this time select _FoxyStreams Repo_.
 2. Video add-ons.
 3. FoxyStreams.
 4. Install.
 5. After installation has completed select FoxyStreams again.
 6. Configure.

Real-Debrid
-----------
 1. Debrid Provider.
 2. RealDebrid.
 3. OKl
 4. Open.
 5. On another device in a browser navigate to https://real-debrid.com/device .
 6. Enter the code displayed.
 7. Go back to settings for FoxyStreams.

Premiumize
----------
 1. Debrid Provider.
 2. Premiumize.
 3. Premiumize API Key.
 4. Enter the API Key found in your Premiumize account dashboard.

Search categories
-----------------
 1. In the _Search categories_ setting section choose the categories to enable.
    You should enable at least one movie category and one TV category.
 2. The _Scene Releases Only_ switch is explained in the main project README.
 3. OK.

Usage
=====
 1. Restart Kodi (you may need to do so twice, the second time being after the
    library update notifications if everything is still blank).
 2. Now you can watch _Night of the Living Dead (1968)_ from your Kodi library.
