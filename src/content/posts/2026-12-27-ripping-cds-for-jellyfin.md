---
title: "Ripping CDs for Jellyfin"
published: 2026-12-27
description: "I started with a small abcde configuration that worked well for single-disc albums, then switched to Whipper after multi-disc soundtracks exposed too many problems."
tags: [abcde, Whipper, Jellyfin, Linux, FLAC, MusicBrainz, Self-hosted]
category: Self-hosted
---

Building a music library on a personal hard drive isn't as easy as it used to be
back in the day when everyone was pirating music. For niche or obscure stuff that
isn't widely available online, I fall back to ripping good old CDs. I run [Jellyfin](
https://jellyfin.org/) on a home server to stream all my media, so I want the
ripped files to have sensible names, correct metadata, and a directory structure
that Jellyfin understands.

## The folder structure

Jellyfin's [music library documentation](
https://jellyfin.org/docs/general/server/media/music/) expects music to be
organized in nested `Artist/Album/` directories. Each album must have its own
dedicated directory. Any CD-ripping software I choose must be able to output this
exact structure; otherwise, it is no good. I'm not going to manually move or rename
files. We'll come back to this later.

## Starting with abcde

I chose [abcde](https://abcde.einval.com/) because it is a small, easy-to-install
command-line tool that does one job well: turn an audio CD into properly named
audio files. This minimal configuration lets me rip an album with `abcde` and
produce the directory structure Jellyfin expects without extra command-line
parameters:

```bash
# Output format
OUTPUTTYPE=flac

# CD device (adjust if needed)
CDROM=/dev/sr0

# CDDB settings
CDDBURL="http://gnudb.gnudb.org/~cddb/cddb.cgi"
CDDBPROTO=6

# Output directory structure
OUTPUTDIR="/path/to/my/albums/"
OUTPUTFORMAT='${ARTISTFILE}/${ALBUMFILE}/${TRACKNUM} - ${TRACKFILE}'

# Encoding options
FLACENCODERSYNTAX=flac
FLACOPTS='-s -e -V -8'

# Paranoid ripping (multiple reads for accuracy)
MAXRIP=3
```

This works great for single-disc albums. Once I started ripping multi-disc albums
like video game soundtracks, it didn't work so well. Jellyfin expects each disc to
be in its own directory, such as `Disc 1` or `Disc 2`, and each track must have the
correct `DISCNUMBER` in its metadata. Remember when I said the file structure
matters? This is why.

I spent hours looking for help online, reading the abcde documentation, and
trying out vibe-coded configurations that turned out to be just hallucinations,
only to realize that abcde is not maintained anymore. The last release was
[over 6 years ago](https://git.einval.com/cgi-bin/gitweb.cgi?p=abcde.git;a=summary).
I was about to fork it just to try a quick, dirty hack to better support my
specific use case when I discovered Whipper.

## Switching to Whipper

I switched to [Whipper](https://github.com/whipper-team/whipper), another CD-ripping
tool that is actively maintained. It also uses MusicBrainz for metadata, supports
AccurateRip verification, writes FLAC tags directly, and has explicit disc-number
variables in its filename templates.

The only problem is that [it requires some setup](
https://github.com/whipper-team/whipper#getting-started). I was super annoyed by
this, given that abcde just works out of the box (until it doesn't). This can take a
few hours if you are unprepared. Whipper needs to get to know the drive better
before it can perform verified rips. As the README suggests, it is better
to use a popular (and ideally short) album for the drive analysis and offset check.

The offset is a one-time calibration for the drive, not something that happens for
every album. Once the drive information and offset are configured, normal rips only
require:

```shell
whipper cd -d /dev/sr0 rip
```

My final Whipper configuration is:

```ini
[whipper.cd.rip]
working_directory = /path/to/my/albums
track_template = %%A/%%D/Disc %%N/%%t - %%n
disc_template = /home/gabriel/.whipper/%%A - %%D/Disc %%N/rip

[drive:MY-HL-DT-ST]
vendor = HL-DT-ST
model = MY-DVD+-RW
release = A1C3
defeats_cache = True
read_offset = 102
```

The drive section is specific to my optical drive. I redacted some information
for privacy reasons. The `read_offset` value should not be copied blindly; it needs
to come from the offset check or the AccurateRip drive database. The doubled
percent signs are required in Whipper's configuration
file because it uses Python-style interpolation.

The track template creates paths just the way Jellyfin wants:

```text
Artist/Album/
├── Disc 1/
│   ├── 01 - First Track.flac
│   └── ...
└── Disc 2/
    ├── 01 - First Track.flac
    └── ...
```

`%D` is the disc title without MusicBrainz's disambiguation text, `%N` is the
current disc number, `%t` is the zero-padded track number, and `%n` is the track
title.

Whipper always generates rip artifacts such as `.cue`, `.log`, `.m3u`, and `.toc`
files. Its `disc_template` controls where those files go. I put them under
`/home/gabriel/.whipper` instead of allowing the default template to clutter
my music library with those unsolicited files.


## The MusicBrainz IPv6 problem

Both abcde and Whipper use MusicBrainz for tagging albums. When I was using abcde,
the MusicBrainz lookup initially failed with an SSL error even though HTTPS worked
from the server with `curl`. The server could resolve MusicBrainz's IPv6 address,
but it had no IPv6 route. `curl` fell back to IPv4, while abcde's Perl MusicBrainz
client did not.

I fixed that by telling the system's address resolver to prefer IPv4. I edited
`/etc/gai.conf` to uncomment this line:

```text
precedence ::ffff:0:0/96 100
```

After that, MusicBrainz lookups worked normally. This is less disruptive than
disabling IPv6 globally, and it leaves other services free to use IPv6 if the
server gets working IPv6 connectivity later. I don't know whether Whipper needs
this setting too, but I'm leaving it in place and documenting it here for now.

## Conclusion

abcde remains a good tool for straightforward single-disc albums. Its small
configuration is easy to understand and it produces exactly the files I need.

For multi-disc albums, Whipper is a better fit. It handles the disc number, track
number, MusicBrainz metadata, and AccurateRip workflow without requiring shell
parameter expansion tricks or a fragile post-encode hook. The setup takes more
work once, but the actual ripping command is simpler afterward. I did not get
either tool to fetch album art consistently, especially for obscure releases, so
I fetch it manually from MusicBrainz. I think I've spent way too much time on
this, so it's good to stop here.
