# ADR034: Keep and sanitise SVG logos

Status: Accepted
Date: 2026-12-04

## Context

Company and sponsor logos need scalable artwork, and avatars do not. An SVG is untrusted active XML, and a file type check cannot show it is safe (website ADR 0036).

## Decision

We will accept SVG for company and sponsor logos only. The API parses each file strictly and rebuilds it from an allowlist of shapes, groups, gradients and clipping. It rejects scripts, event handlers, `foreignObject`, DTDs, external references, a depth over 64, more than 10,000 elements and files over 5 MiB. It sanitises before storing and again when serving. Logos render as plain `img` elements, and the image optimiser's SVG option stays off. Avatars are raster images converted to fixed-size WebP.

## Consequences

Logos stay sharp at any size. The sanitiser is security-sensitive code that must be ported and tested, and admins must preview artwork after an upload. Fonts, CSS, filters, animation and linked images are not supported.

We considered converting logos to WebP and chose to keep vector logos.
