# Beets on TOS privacy policy

The NAS owner operates this Beets instance. It keeps imported music, paths, artist and album metadata, tags, album art, configuration, and import logs locally. Beets uses this data to organise, play and catalogue music. The web browser exposes the library to devices that can reach its port. Access should be limited to a trusted network or protected by a reverse proxy with authentication.

Metadata matching, cover art, genre matching and acoustic fingerprinting can send album, track, artist or audio-fingerprint information to the providers enabled by the Beets configuration, including MusicBrainz, Cover Art Archive, Last.fm or AcoustID. Local tagging with online plugins disabled processes files on the NAS. LinuxServer's registry receives normal download metadata when the NAS retrieves the container image.

Music and metadata remain until the user removes them, subject to NAS backup retention. Use Beets commands to inspect, adjust or delete the catalogue and original files. Contact the NAS administrator to manage access, logs and backup copies. For packaging issues, contact the maintainer through the [package repository](https://github.com/LuYifei-TOS-Apps/tos-beets/issues).
