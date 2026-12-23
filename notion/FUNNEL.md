# How the funnel is counted

```
Screened  →  Applied  →  Got a reply  →  First interview  →  Round 2  →  Final  →  Offer
```

Each application counts once at each stage (two roles at one company count as two). A stage includes everyone who got past it: if you reached a final, you're also counted in Round 2 and First interview.

| Stage | Counted as |
|---|---|
| **Screened** | Every row in the Job Application Tracker |
| **Applied** | `Tier` is not `Skipped` (an empty Tier counts as not skipped) and `Status` is set |
| **Got a reply** | Applied, and `Status` is no longer `Applied` |
| **First interview** | `Furthest Stage` is First interview, Round 2, Final or Offer |
| **Round 2** | `Furthest Stage` is Round 2, Final or Offer |
| **Final** | `Furthest Stage` is Final or Offer |
| **Offer** | `Furthest Stage` is Offer |

`Furthest Stage` only ever moves forward. A rejection after a final stays at Final. That's the point: you're measuring how far you got, not where it ended.

**What counts as a final:** the last step before an offer decision, usually a case, a CEO round or a panel. If you were invited to a final that was cancelled, or you didn't hand in the final assignment, it still counts as reaching Final. Write what happened in `Rejection Reason` so the number stays honest.

## Conversion rates the skill reports

- **Applied → Got a reply:** how many companies answer at all. Most job seekers find well over half never reply. That's normal.
- **Got a reply → First interview:** of the companies that answered, how many wanted to talk
- **Applied → First interview:** is your CV getting you through the door?
- **First interview → Round 2:** do you come across well in a first conversation?
- **Round 2 → Final:** do you hold up on depth?
- **Final → Offer:** do you close?
- **Warm vs cold:** First-interview rate with `Warm Route` ticked vs not ticked

The weakest step is where to spend your time next week.

## Example queries

The tracker skill runs these through the Notion connector in SQL mode. Replace the collection URL with your own.

Two things that matter here, both found in testing:
- **Wrap `Tier` and `Warm Route` in `COALESCE`.** Rows where you left them empty otherwise drop out of the count without any warning.
- **Each query reads one database.** Querying two databases together isn't available on every Notion plan, so the funnel only uses the Job Application Tracker.

```sql
-- Funnel
SELECT
  COUNT(*) AS screened,
  SUM(CASE WHEN COALESCE("Tier",'') != 'Skipped' AND "Status" IS NOT NULL THEN 1 ELSE 0 END) AS applied,
  SUM(CASE WHEN COALESCE("Tier",'') != 'Skipped' AND "Status" IS NOT NULL AND "Status" != 'Applied' THEN 1 ELSE 0 END) AS got_reply,
  SUM(CASE WHEN "Furthest Stage" IN ('First interview','Round 2','Final','Offer') THEN 1 ELSE 0 END) AS first_interview,
  SUM(CASE WHEN "Furthest Stage" IN ('Round 2','Final','Offer') THEN 1 ELSE 0 END) AS round_2,
  SUM(CASE WHEN "Furthest Stage" IN ('Final','Offer') THEN 1 ELSE 0 END) AS final,
  SUM(CASE WHEN "Furthest Stage" = 'Offer' THEN 1 ELSE 0 END) AS offer
FROM "collection://YOUR-TRACKER-ID"

-- Warm vs cold
SELECT COALESCE("Warm Route",'__NO__') AS warm,
  SUM(CASE WHEN COALESCE("Tier",'') != 'Skipped' AND "Status" IS NOT NULL THEN 1 ELSE 0 END) AS applied,
  SUM(CASE WHEN "Furthest Stage" IN ('First interview','Round 2','Final','Offer') THEN 1 ELSE 0 END) AS interviews
FROM "collection://YOUR-TRACKER-ID"
GROUP BY 1

-- Which knockouts cost you the most roles (Knockouts is a list, so check each value)
SELECT k.value AS knockout, COUNT(*) AS n
FROM "collection://YOUR-TRACKER-ID", json_each("Knockouts") AS k
WHERE "Tier" = 'Skipped'
GROUP BY 1 ORDER BY n DESC

-- Why you're being rejected
SELECT "Rejection Category", COUNT(*) AS n
FROM "collection://YOUR-TRACKER-ID"
WHERE "Rejection Category" IS NOT NULL
GROUP BY 1 ORDER BY n DESC
```

## Check it against your calendar

Once a month, ask the tracker skill to check your funnel against your calendar. Interviews that are on your calendar but missing from Notion get flagged, so `Furthest Stage` stays correct. That's how I found the gaps in mine.
