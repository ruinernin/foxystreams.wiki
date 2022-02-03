This guide assumes a clean install of Kodi v19 Matrix. The end result of following
the steps below is FoxyMeta paired with FoxyStreams, with library content being
selected based on collections in Trakt.

Requirements
============

 * Network connected device running Kodi v19.
 * Premium account on [Real-Debrid](https://real-debrid.com/) or
   [Premiumize.me](https://www.premiumize.me/).
 * Free or VIP account on [Trakt](https://trakt.tv/).
 * ~10 minutes of time.


Install Repos
=============

 1. Settings/cog icon.
 2. File manager.
 3. Add source
    1. Select `<None>`.
    2. Enter `https://ruinernin.github.io/kodi/`
    3. Enter a unique name, e.g. `foxy`
    4. OK
 4. Back up to settings.
 5. Add-ons.
 6. Install from zip file, a message about unkown sources appears.
    1. Settings.
    2. Enable `Unknown sources` switch. Read the message and decide action.
    3. Back up, select Install from zip file again.
 7. Install the two _non `-beta`_ repos source added (e.g. `foxy`).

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
 1. RealDebrid settings category
 2. Enable
 3. OK
 4. Open FoxyStreams and follow auth instructions

Premiumize
----------
 1. Premiumize settings category
 2. Enable
 3. Premiumize API Key
    * Enter the API Key found in your Premiumize account dashboard.

Multiple Debrid
---------------
If you're using multiple debrid services use the priority setting to set the
order of preference with a lower number meaning a higher priority. All found
magnets are initially checked against the cache of the highest priority service
with the uncached results then checked against the next service by priority.
This process is repeated until either all results are found to be cached or all
services are exhausted.

If an uncached result is selected it is added to the debrid service with the
highest priority.

Search categories
-----------------
These categories are only respected by the TorrentAPI scraper of FoxyStreams.

 1. In the _Search categories_ setting section choose the categories to enable.
    You should enable at least one movie category and one TV category.
 2. The _Scene Releases Only_ switch is explained in the main project README.


Install FoxyMeta
================
 1. Install FoxyMeta from repo.
 2. Configure
  1. Authorize trakt
  2. Configure autosync as appropriate
  3. Do force sync as appropriate
 3. Go to Videos -> Files
    * Set content movies & single folder on movies dir
    * Set content TV on TV dir

Usage
=====
 1. Restart Kodi (you may need to do so twice, the second time being after the
    library update notifications if everything is still blank).
 2. Now you can watch _Night of the Living Dead (1968)_ from your Kodi library.
