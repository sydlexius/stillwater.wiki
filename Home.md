# Stillwater

Stillwater is a self-hosted web application for managing artist metadata (NFO files) and images across media streaming platforms (Emby, Jellyfin, Kodi).

## Quick Links

- [Installation](Installation) -- Docker setup, volumes, first-time configuration
- [Configuration](Configuration) -- Environment variables, YAML config, scanner exclusions
- [User Guide](User-Guide) -- Overview of features with links to the in-app guide
- [Developer Guide](Developer-Guide) -- Architecture, contributing guidelines, build setup
- [Reverse Proxy](Reverse-Proxy) -- SWAG and Nginx configuration examples
- [Troubleshooting](Troubleshooting) -- Common issues and how to resolve them
- [FAQ](FAQ) -- Frequently asked questions

## What It Does

- Fetches artist biographies, genres, styles, moods, and formation dates from multiple metadata providers (MusicBrainz, Fanart.tv, TheAudioDB, Last.fm, Discogs, Wikidata, Deezer)
- Downloads and manages artist images (thumbnails, fanart, logos, banners) with side-by-side comparison and cropping
- Writes standard NFO files that Emby, Jellyfin, and Kodi can read natively
- Adapts file naming and NFO format to match your chosen media server's conventions
- Runs quality rules against your library and notifies you of missing or incomplete metadata
- Connects to Emby, Jellyfin, and Lidarr to import artist lists, push metadata updates, and trigger library refreshes

## Source

GitHub: [sydlexius/stillwater](https://github.com/sydlexius/stillwater)

License: GPL-3.0
