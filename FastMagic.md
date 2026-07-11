# Moira: fast-magic MIME Type Assignment

## Overview

`Moira`<sup>1</sup> (also known as `fast-magic`) identifies file formats using fast, custom binary inspection and assigns MIME types so downstream systems (preview generation, file handling, and application dispatch) can route files correctly.

Its primary goal is to speed up detection [performance](#benchmarking-moira) of many common file formats (PDF, PNG, MP4, etc). When `Moira` cannot identify a file type, it falls back to `libmagic` (the same library used by the **file**(1) tool), which itself falls back to the Shared MIME-info database if necessary.<sup>2</sup>

`Moira` often outperforms `libmagic` on speed and can also recognize additional, older formats (for example, legacy image files) that `libmagic` may miss — useful when previewing archival file collections.

`Moira` is enabled by default. To disable it, set `FastMagic` to false in the [main configuration file](https://github.com/leo-arch/clifm/blob/master/misc/clifmrc).

Since version 1.28.5, `Moira` can be used as a standalone file type identification tool using the `--mime-type` command-line switch. For example:

```sh
clifm --mime-type ~/Downloads/old_image.ilbm
```

<sup>1</sup> The name `Moira` comes from the Greek word `moira`, related to destiny. In Greek mythology, the `Moirai` (Clotho, Lachesis, and Atropos) weave human fate. By assigning a MIME type, `Moira` likewise determines a file's “destiny” — for example, how it will be opened or how a preview will be generated.

<sup>2</sup> The Shared MIME-info database is consulted via **mimetype**(1) or **xdg-mime**(1), in that order. If neither tool is available on the system, this check is skipped.

## Benchmarking Moira

Performance of `Moira` compared to other similar tools (test performed over 541 files using `time`):

```sh
$ clifm --mime-type ~/Downloads/*
real	0m0.259s
user	0m0.106s
sys	0m0.142s

$ file --mime-type ~/Downloads/*
real	0m1.150s
user	0m0.254s
sys	0m0.837s

$ mimetype ~/Downloads/*
real	0m0.898s
user	0m0.594s
sys	0m0.203s
```
---

The remainder of this document outlines the principles guiding MIME type assignments.

## Core Principle: Alignment-First Design

**Before assigning a custom MIME type to an identified format, consult existing standards in this order:**

1. **IANA Media Types Registry** (https://www.iana.org/assignments/media-types/)
2. **file(1) magic database** and its MIME type assignments
3. **Shared MIME-info database** (https://gitlab.freedesktop.org/xdg/shared-mime-info/)

Use the first match found. Only create a custom type if none of these sources define one for the format.

## MIME Type Categories

### Officially Registered Types

For formats with IANA-registered MIME types, use them exactly as registered:

| Format | MIME Type | Source |
|--------|-----------|--------|
| GZIP | `application/gzip` | IANA |
| ZIP | `application/zip` | IANA |
| PDF | `application/pdf` | IANA |
| MP4 Video | `video/mp4` | IANA |
| JPEG Image | `image/jpeg` | IANA |

### Unregistered But Widely Recognized Types

For formats recognized by `file(1)` or Shared MIME-info but not IANA-registered, use the established type:

| Format | MIME Type | Source |
|--------|-----------|--------|
| bzip2 | `application/x-bzip2` | file(1) |
| XZ compressed | `application/x-xz` | file(1) |
| 7-Zip | `application/x-7z-compressed` | Shared MIME-info |
| FLAC Audio | `audio/x-flac` | Shared MIME-info |

### Custom Types for Newly Identified Formats

For formats identified by `fast-magic` but not found in any of the above sources, assign a custom type using the `x-` prefix following these guidelines:

#### Type Hierarchy

Choose the primary category based on the format's fundamental nature:

- **`video/x-*`**: Video formats (containers, codecs, proprietary video)
- **`audio/x-*`**: Audio formats (containers, codecs, proprietary audio)
- **`image/x-*`**: Image formats (bitmaps, vectors, proprietary graphics)
- **`text/x-*`**: Text-based formats (markup, code, documents)
- **`application/x-*`**: Everything else (compressed archives, executables, data formats, mixed-media)

#### Naming Convention

Type names should be:
- **Descriptive**: Clearly identify the format or source application
- **Lowercase with hyphens**: Follow MIME type conventions
- **Concise**: Avoid redundancy (e.g., use `video/x-bink` not `video/x-bink-video-format`)

#### Examples

| Format | Identification | MIME Type | Rationale |
|--------|----------------|-----------|-----------|
| 3D Movie Maker video | Proprietary video format from Microsoft | `video/x-3d-movie-maker` | Primary purpose is video; format is proprietary to a specific application |
| Bink video | RAD Game Tools video codec | `video/x-bink` | Video container/codec; widely used in games |
| Custom game data | Proprietary binary game asset format | `application/x-game-assets` | Mixed-media; not primarily video/audio/image |
| Uncommon text markup | Domain-specific markup language | `text/x-mydsl` | Text-based; specific to a domain |

## The `x-` Prefix Convention

The `x-` prefix (per RFC 6838) indicates:

- **Non-standard**: The type is not IANA-registered
- **Real identification**: The format has been genuinely identified, not guessed
- **Future-ready**: If the format gains adoption, this type is a natural candidate for standardization without renaming

**Do not use `x-` as a catch-all for "unknown" formats.** Assign custom types only when you've positively identified the format through magic signatures or structural analysis.

## Integration with Downstream Systems

MIME types assigned by `fast-magic` are semantic labels designed for flexible routing. Consuming systems (like preview handlers) can:

- Use regex patterns to group related types (`video/.*`)
- Define fallback chains per type (`video/x-bink=ffmpeg;mplayer`)
- Extend mappings without modifying `fast-magic`

Example from clifm preview config:
```
video/.*=ffmpeg;mpv;mplayer
audio/.*=ffmpeg;sox
image/.*=convert;imagemagick
```

## Contributing New Format Identifications

When submitting new magic signatures or formats to `fast-magic`:

1. **Check it is not already implemented**: Verify the [source code](https://github.com/leo-arch/clifm/blob/master/src/fast_magic.c) and make sure the new format/signature is actually missing
2. **Verify the format identification**: Ensure your magic signature correctly identifies the target format with minimal false positives
3. **Research existing MIME types**: Check IANA, file(1), and Shared MIME-info before proposing a custom type
4. **Follow the naming convention**: Use the appropriate category and describe the format clearly
5. **Document your choice**: Include a comment explaining why you selected that specific MIME type
6. **Consider alignment**: If your proposed type differs from `file(1)` or Shared MIME-info for the same format, discuss the rationale in your contribution

## Future Standardization

Custom `x-` prefixed types may eventually become standardized. If a format you've identified gains wider adoption:

- The type remains stable (no renaming needed)
- Consider submitting the format and proposed MIME type to the Shared MIME-info database
- Document any standardization changes for users

---

## References

- RFC 6838: Media Type Specifications and Registration Procedures
- IANA Media Types Registry: https://www.iana.org/assignments/media-types/
- file(1) Manual: https://man7.org/linux/man-pages/man1/file.1.html
- Shared MIME-info Database: https://gitlab.freedesktop.org/xdg/shared-mime-info/

