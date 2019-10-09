Overview
========
There are plenty of plugins which already provide the feature set this plugin intends to provide. However the goal of this plugin is to provide a minimal feature-set, hopefully meaning it is; _fast_; easily forkable; easily maintainable; easily extended; easy to use; and easily audited. The priorities being pretty much in that order.

TL;DR
-----
Goal: [**KISS**](https://en.wikipedia.org/wiki/KISS_principle)

Current plugins: [**SNAFU**](https://en.wikipedia.org/wiki/SNAFU)

What it is
==========
 * A bridge between media metadata and media files on a Debrid service.
 * Plugins such as [OpenMeta](https://github.com/a4k-openproject/plugin.video.openmeta/) are the expected consumers. 
 * Searches _one_ location at a time.
 * Clearly indicates cached vs. uncached content
 * Adds selected uncached content to user Debrid service.

What is is **not**
===================
 * A nice UI. A very limited UI should be provided. That should be left up to the consumer entirely.
 * A provider of media, it provides glue between metadata APIs and Debrid service APIs only.

Support
=======
No. This is a personal project. Expect _no_ end-user support.

Pull Requests
=============
PR's are welcome but do not be offended if rejected.