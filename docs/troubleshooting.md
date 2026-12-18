# When a tag won't update

A tag that has stopped updating looks exactly like a tag that is working
perfectly. This page is about telling the difference, and then about the
handful of things that are usually actually wrong.

## First: the panel is never evidence

E-paper holds its last picture with no power at all. That's the point of it,
and it means a tag with flat batteries, a tag that lost the AP, and a tag
that's perfectly fine but has nothing new to show are **visually identical**.
There's no blank screen and no error message.

So don't debug by looking at the tag. Ask the AP.

The one exception is the moment you put batteries in: a tag redraws when it
powers up. If the screen changes within a few seconds, power came up. If it
doesn't change at all, the cells aren't making contact. After that moment
you're blind again.

## The four fields worth looking at

Open `http://<ap-address>/get_db?mac=<TAG-MAC>` in a browser, or:

```sh
curl -s "http://<ap-address>/get_db?mac=00124B00XXXXXXXX"
```

| Field | What it tells you |
|---|---|
| `lastseen` | A unix timestamp of the tag's last check-in. **If this isn't advancing, nothing else matters** — the tag isn't talking and everything below is noise |
| `#fetched` inside `modecfgjson` | When the AP last downloaded your URL (Image URL mode). Missing entirely means it never has |
| `hash` | All zeros means the AP has **never successfully delivered content** to this tag, no matter what the panel is showing |
| `pending` | Content is queued for the tag. A number that climbs while `hash` stays zero means the AP keeps queueing and the tag keeps not collecting |

The AP also keeps its own log, which is the ground truth for whether it's
fetching from you at all:

```sh
curl -s "http://<ap-address>/edit?download=/log.txt" | tail -40
```

Every fetch appears as `http getImgURL <url>`. If your URL isn't in there, the
AP isn't pulling it, and the problem is at the AP end rather than in whatever
is generating your picture.

## Work through it in this order

**1. Is the tag talking?** `lastseen` advancing every minute or so means yes.
If it's hours or days stale, skip everything else and go to *Power* below.

**2. Is the AP fetching your URL?** Check the log. If not, check the tag's
`contentMode` is 7 and its `modecfgjson` has the URL you expect.

**3. Is the AP delivering to the tag?** `hash` non-zero means yes. All zeros
with the tag talking and the AP fetching means it's queueing but not landing —
see *The 304 trap* below.

## Power: the cause that looks like everything else

A tag with marginal batteries, or batteries that aren't held firmly against
their contacts, fails in a way that looks like a radio problem, a
configuration problem, or an AP problem. It checks in for a while and then
goes quiet for minutes. Image transfers queue and never complete. The panel
keeps showing old content.

The giveaway is `lastseen` going erratic — a run of check-ins, then a long
silence, then another run.

A quick refresh needs far less power than a full redraw, and a redraw needs
less than a sustained radio transfer, so a weak tag can look half-alive for a
long time. One of these turned out to be a snapped battery cover that wasn't
pressing the cells onto their contacts. Fresh cells and a cover that holds
them took `batteryMv` from 2609 to 3113 and fixed everything that three
evenings of software debugging hadn't.

If `batteryMv` is below about 2600, suspect the batteries before anything else.
Note the reading is only as fresh as the last check-in, so a tag that died
weeks ago shows the voltage it had then.

## The 304 trap

If you serve your own images (Image URL mode), this one is worth knowing about
before it costs you an evening.

The AP sends `If-Modified-Since`, and [going-further.md](going-further.md)
suggests answering `304 Not Modified` to save the tag a redraw. That's good
advice with one sharp edge: **the AP only rebuilds a tag's image when a fetch
returns 200.** If it ends up holding no content for the tag while your picture
hasn't changed, it will refetch on schedule forever, get a 304 every time, and
never look past it.

Symptom: the AP fetches your URL regularly, `hash` stays all zeros, and the
panel sits on whatever it last drew. Nothing you do to the tag helps, because
nothing is wrong with the tag.

The fix is to check the AP's `hash` for your tag, and if it's all zeros, change
your image's `Last-Modified` to force a 200 on the next fetch. Restarting
whatever serves the image usually does it by hand.

## Two readings that are briefly garbage

Just after a battery pull, while a tag is reassociating, `hwType`, `batteryMv`
and `temperature` can all report nonsense — values like `hwType 251`,
`13578 mV` and `96 °C` that persist for several minutes before settling to the
real ones. They fix themselves. Re-read before you act on them; it's easy to
build a whole theory on a `hwType` that doesn't exist.

## LQI isn't comparable between tag sizes

`LQI` is a link quality number, and it's tempting to read a low one as a weak
signal. But the tag generations report it on different scales:

| Tags | Typical `LQI` |
|---|---|
| 6" (`ver 47`) | 39–59 |
| 2.9" / 2.2" / 1.6" (`ver 41`/`43`) | 156–206 |

A 6" tag sitting at 56 is normal, not sick — it reads 56 when it's healthy and
56 when its batteries are dying. Compare a tag against its own history, or
against another tag of the same size, and use `RSSI` for actual signal
strength.

## Intervals: two traps

**Anything under three minutes silently becomes an hour.** The AP multiplies
your interval by 60 and then applies `if (interval < 180) interval = 60 * 60`,
and the comparison is in *seconds*. So asking for a 1- or 2-minute interval
gets you 60 minutes, with no warning. Three is the lowest positive value that
means what it says.

**`-1` is fast but has been seen to stall.** It bypasses the clamp and fetches
every 0–59 seconds, which is great for latency. In one case it fetched reliably
for twelve minutes and then stopped entirely: the next-update time ran down,
expired without a fetch, rescheduled once and then went negative and sat there
for hours. A positive interval didn't show the problem. If you don't genuinely
need sub-minute updates, use a positive interval of three or more.

Worth knowing either way: **the AP fetches on its own timer, whether or not the
tag is listening.** A tag here with `"interval":"5"` had its URL fetched every
five minutes without a miss for eight and a half days while the tag itself was
dead. So a fetch in the log proves the AP is working; it proves nothing about
the tag.

## Don't rewrite a config that hasn't changed

`POST /save_cfg` clears the AP's stored content hash for that tag, which forces
a full image retransfer. If a script of yours calls it on every run, every run
silently wipes and re-sends the picture. Compare the existing `contentMode`,
`modecfgjson` and `alias` first and skip the write when nothing differs.

## `/get_db` only shows you nine tags

A plain `GET /get_db` returns the first nine. If you have more, the rest are on
later pages: `GET /get_db?pos=9`, `?pos=18` and so on. Or ask for one directly
with `?mac=<MAC>`.

This is an easy one to lose an evening to — it's entirely possible to configure
the wrong tag very carefully while the one you meant is sitting on page two.

## The AP remembers tags that have left

Tags stay in the database after they've gone elsewhere, with whatever voltage
and status they last reported. A row in `/get_db` is not evidence that the
hardware is in your house. Check `lastseen` before planning anything around a
tag.
