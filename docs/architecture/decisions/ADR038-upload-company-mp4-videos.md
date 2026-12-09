# ADR038: Upload company MP4 videos

Status: Accepted
Date: 2026-12-04

## Context

Company representatives supply MP4 files as well as YouTube links. One was a 190 MB H.264 and AAC file. Buffering uploads or playback responses would waste memory (website ADR 0023).

## Decision

We will keep YouTube embeds and accept MP4 uploads from admins, up to 256 MiB, as a raw file. The API checks the declared and the streamed size and the MP4 file-type box, spools to a temporary file, streams to MinIO under a separate prefix and removes the temporary file. Playback is streamed through the API, with byte ranges and `HEAD`, native controls and no autoplay. It is allowed only for an active company whose rank allows promotional videos. Responses are not cached.

## Consequences

Memory stays low, and a deactivation or rank change takes effect at once. Traefik and the API must allow bodies of 256 MiB, and the server needs temporary disk space. A failed save can leave an unreferenced upload. Files are not transcoded, so H.264 and AAC are the supported encoding. Students cannot upload videos.
