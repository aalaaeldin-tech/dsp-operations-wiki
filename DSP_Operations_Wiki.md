# Digital Service Providers (DSPs) — Operations Wiki

> **Audience:** Music-distribution operations, content delivery, metadata QC, rights management, editorial, and support teams  
> **Coverage:** Major global and MENA DSPs, including Spotify, Apple Music, YouTube Music, Amazon Music, Deezer, Anghami, TikTok, Meta, and Snapchat  
> **Version:** 1.0 — 28 July 2026  
> **Document owner:** Operations  

---

## How to use this wiki

This is a working operations manual. Use it to:

- prepare and quality-check releases before delivery;
- understand how DSPs receive, display, monetize, and report music;
- troubleshoot delivery, mapping, availability, and rights issues;
- manage artist profiles and editorial opportunities;
- document escalations consistently;
- train new operations team members.

Platform rules, commercial terms, supported formats, and portal features change. The current contract, delivery specification, style guide, and partner documentation always override this wiki.

### Quick navigation

1. [DSP fundamentals](#1-dsp-fundamentals)
2. [The digital music supply chain](#2-the-digital-music-supply-chain)
3. [Release metadata](#3-release-metadata)
4. [Assets and technical QC](#4-assets-and-technical-qc)
5. [Identifiers](#5-identifiers)
6. [Rights, ownership, and policies](#6-rights-ownership-and-policies)
7. [Release operations workflow](#7-release-operations-workflow)
8. [Updates, takedowns, and catalogue transfers](#8-updates-takedowns-and-catalogue-transfers)
9. [Artist mapping and profile management](#9-artist-mapping-and-profile-management)
10. [Editorial and release marketing](#10-editorial-and-release-marketing)
11. [Royalties, statements, and analytics](#11-royalties-statements-and-analytics)
12. [Platform directory](#12-platform-directory)
13. [Troubleshooting playbooks](#13-troubleshooting-playbooks)
14. [Escalation standards](#14-escalation-standards)
15. [Operational controls and KPIs](#15-operational-controls-and-kpis)
16. [Templates](#16-templates)
17. [Glossary](#17-glossary)
18. [Official references](#18-official-references)

---

# 1. DSP fundamentals

## 1.1 What is a DSP?

In music operations, a **Digital Service Provider (DSP)** is a digital platform that makes music available to consumers. The term includes:

- subscription and advertising-supported streaming services;
- download stores;
- video and music-video services;
- social and short-form video platforms;
- user-generated-content platforms using audio recognition;
- DJ download and streaming stores;
- regional streaming services;
- fitness, gaming, telecom, and other licensed music services.

Not every DSP uses the same business model. A service may combine several models.

| Model | Consumer experience | Typical monetization |
|---|---|---|
| Subscription streaming | On-demand listening | Share of subscription revenue |
| Ad-supported streaming | Free listening with ads | Share of advertising revenue |
| Download | Permanent digital purchase | Per-unit wholesale or revenue share |
| UGC/social | Music used in user videos or creations | Licensed usage, creation, view, or revenue-share model |
| Video | Official videos, art tracks, UGC | Advertising and subscription revenue |
| DJ store | Download or DJ-integrated streaming | Per-download or subscription revenue |
| Radio/non-interactive | Programmed listening | Statutory, direct, or platform licensing model |

## 1.2 DSP, distributor, label, and artist

| Party | Main responsibility |
|---|---|
| Artist/rights holder | Owns or controls rights; supplies accurate content and approvals |
| Label | Develops and markets releases; manages recording rights and label metadata |
| Distributor/aggregator | Validates, packages, delivers, updates, reports, and pays according to its agreement |
| DSP | Ingests, displays, makes available, monetizes, and reports usage |
| Publisher/PRO/CMO/MLC | Administers composition rights or related royalties |
| UGC rights administrator | Delivers references, manages claims, conflicts, allowlists, and disputes |

## 1.3 What a DSP does not normally do

A DSP usually does not:

- accept ordinary music deliveries by email;
- correct distributor-supplied release metadata directly for the label;
- decide who owns a master merely because an ISRC exists;
- guarantee playlist placement;
- guarantee a fixed per-stream rate;
- resolve a contractual rights dispute without evidence;
- preserve URLs, streams, playlist positions, or reviews after an incorrect takedown and redelivery.

---

# 2. The digital music supply chain

## 2.1 Standard flow

1. Rights holder approves audio, artwork, metadata, rights, territories, and release plan.
2. Operations creates the release in the delivery system.
3. QC validates metadata, assets, identifiers, rights, and dates.
4. Distributor sends the release and commercial deal terms to selected DSPs.
5. DSP ingests and validates the package.
6. DSP maps artists, creates product pages, and schedules availability.
7. Operations verifies pre-release or live pages.
8. Marketing/editorial teams activate campaign tools.
9. DSP reports usage and revenue.
10. Distributor normalizes statements and accounts to rights holders.

## 2.2 DDEX

**DDEX** is a music-industry standards organization. Its **Electronic Release Notification (ERN)** standards support the communication of releases, resources, and deal terms from record companies or distributors to DSPs. A delivery may include:

- release and track metadata;
- sound recordings, videos, images, and other resources;
- identifiers;
- contributors;
- release dates;
- territory and usage rights;
- commercial model and takedown/update instructions.

DDEX is a standard, not a universal guarantee that every DSP interprets every field identically. Each recipient may support a specific ERN version, release profile, controlled vocabulary, or partner-specific rule.

## 2.3 Delivery states

Use these internal states consistently:

| State | Meaning |
|---|---|
| Draft | Incomplete and not ready for QC |
| Awaiting information | Blocked by missing approval, rights, metadata, or assets |
| QC failed | Checked and returned for correction |
| QC passed | Complete and approved for delivery |
| Delivered | Sent to the DSP or distributor |
| Ingesting | Accepted for processing but not confirmed live |
| Rejected | Failed recipient validation or policy review |
| Scheduled | Ingested and set for future availability |
| Live | Verified available in intended territories |
| Update pending | Metadata or asset correction is processing |
| Takedown pending | Removal instruction is processing |
| Removed | Confirmed unavailable in intended territories |

Do not treat “delivered” as “live.”

---

# 3. Release metadata

## 3.1 Metadata hierarchy

### Release-level fields

- release title and version;
- display artist(s);
- label name;
- product identifier: UPC/EAN/GTIN or approved proprietary equivalent;
- original release date;
- digital release/start date;
- release type;
- primary and secondary genre, where supported;
- language;
- copyright lines;
- artwork;
- territories and deal dates;
- parental advisory or explicit designation;
- preorder/start-of-preview information, where supported.

### Track-level fields

- track title and version;
- primary, featured, remixer, and other display artists;
- ISRC;
- track number and disc number;
- audio language;
- explicit/clean/instrumental designation;
- genre, where supported;
- recording year;
- preview start, where supported;
- contributors and roles;
- production and publishing information;
- lyrics, where supported;
- audio resource and duration.

## 3.2 Title rules

- Enter the official title exactly as approved.
- Put version information in the version/subtitle field when the schema supports it.
- Do not add promotional phrases such as “New Single,” “Official Audio,” “Out Now,” prices, dates, URLs, or platform names.
- Do not use “Remix,” “Live,” “Acoustic,” “Instrumental,” “Radio Edit,” “Sped Up,” or “Slowed” unless the audio is genuinely that version.
- Apply consistent capitalization according to language and the recipient’s style guide.
- Do not translate a title unless an authorized localized-title field is available.
- Preserve intentional punctuation only when it is part of the official title and accepted by the receiving DSP.
- Avoid unnecessary artist names in titles when artists are already credited in contributor fields.

## 3.3 Artist roles

| Role | Operational meaning |
|---|---|
| Primary artist | Main performer whose profile should carry the release |
| Featured artist | Guest performer displayed as a featured credit |
| With artist | Collaborating display artist where supported |
| Remixer | Creator of the remix |
| Composer | Writer of the music/composition |
| Lyricist | Writer of lyrics |
| Producer | Person responsible for production |
| Performer | Instrumental or vocal performer |
| Conductor/orchestra/choir | Classical-specific contributor role |

Rules:

- Use a contributor’s full professional name.
- Keep spelling identical across the catalogue unless an approved name change applies.
- Do not use a group name as an individual songwriter unless contractually and technically correct.
- Do not place featured artists only in the title; populate the correct role.
- Provide existing DSP artist IDs/URLs during delivery when supported.
- Verify that “Various Artists” is used only when the release qualifies under the recipient’s rules.

## 3.4 Release types

Do not determine release type from marketing language alone. The DSP may classify it from track count and duration.

| Internal type | Practical use |
|---|---|
| Single | One track, or a small product classified as a single by the DSP |
| EP | Multi-track short-form release |
| Album | Longer multi-track release |
| Compilation | Collection involving multiple artists or previously issued recordings |
| Deluxe/expanded | Materially expanded edition of an existing product |
| Bundle | Product combining eligible resource types where supported |

Platform display classification may differ. Never promise the label that every DSP will show the same category.

## 3.5 Dates

- **Original release date:** first legitimate public release of the content.
- **Digital release date/start date:** when the current product becomes available.
- **Preorder date:** when a purchase or save action begins, where supported.

For catalogue transfers and redeliveries, preserve the original release date. Do not reset it to make old recordings appear new.

## 3.6 Copyright lines

### ℗ line (P-line)

Identifies the party associated with the copyright in the sound recording for the stated year.

Example:

`℗ 2026 Example Records`

### © line (C-line)

Identifies the party associated with copyright in the release-level artwork, packaging, or other product material for the stated year.

Example:

`© 2026 Example Records`

The lines are rights statements, not substitutes for contracts or chain-of-title evidence.

## 3.7 Language, script, and localization

- Identify the language of the audio separately from the language/script of the metadata where schemas distinguish them.
- Use Arabic script for an official Arabic title; use Latin transliteration only in an authorized localization field.
- Do not mix translations, transliterations, and original titles in one field unless required by the platform’s current style guide.
- Confirm Arabic artist spelling across releases to prevent duplicate profiles.
- For bilingual branding, establish a canonical display name and documented alternatives.

## 3.8 Explicit content

Mark a track explicit when required by the platform or local rules. Check:

- strong or sexual language;
- references to violence, drugs, or discriminatory language;
- explicit artwork or video;
- whether a genuinely edited clean version exists.

Never label an unchanged explicit recording as clean. A clean edit is a distinct recording and normally requires its own ISRC.

## 3.9 Genres

- Select the closest supported genre; controlled vocabularies differ by DSP.
- Do not create exact cross-platform mappings that imply unavailable genres are identical.
- Maintain a governed internal genre map with: source genre, DSP genre, confidence, reviewer, and last-updated date.
- Beatport and other specialist stores require especially accurate electronic genre/subgenre mapping.

---

# 4. Assets and technical QC

## 4.1 Audio master

Preferred operational master:

- lossless WAV;
- stereo;
- native sample rate and bit depth;
- no lossy-to-lossless transcoding;
- correct channel orientation;
- no clipping, corruption, unexpected silence, speed change, or truncation;
- exact intended version.

Do not create a “high-resolution” file by upsampling a lower-quality source.

### Audio QC checklist

- [ ] File opens and plays fully.
- [ ] Duration broadly matches metadata and approved master.
- [ ] Beginning and ending are intentional.
- [ ] No unintended silence.
- [ ] No digital clipping, clicks, dropouts, distortion, or watermark.
- [ ] Left/right channels are correct.
- [ ] Track order matches approved sequence.
- [ ] Explicit status is correct.
- [ ] Version title matches audio.
- [ ] No duplicate or missing files.
- [ ] Audio checksum or fingerprint is retained internally.

## 4.2 Spatial and immersive audio

Dolby Atmos and other immersive formats require a recipient-enabled delivery path and an approved immersive master. Operations should verify:

- DSP support and eligible territories/devices;
- required ADM BWF or other accepted package;
- stereo-to-immersive relationship;
- matching ISRC policy under the delivery agreement;
- loudness and true-peak requirements;
- timing alignment with stereo;
- correct language and version metadata;
- approved immersive QC report.

Never assume a DSP accepts Atmos merely because its consumer app supports playback.

## 4.3 Artwork

Safe cross-platform operational baseline:

- square;
- high-resolution RGB;
- sharp, correctly oriented, and not stretched;
- no unintended borders;
- no URLs, QR codes, prices, contact information, or store logos;
- no misleading platform badges;
- no unauthorized trademarks or third-party images;
- text matches supplied metadata;
- parental advisory marking is used only when appropriate.

The exact pixel size, file size, format, and color-profile requirements must be checked against the current distributor/DSP specification.

### Artwork QC

- [ ] Artist and title match metadata.
- [ ] Correct artwork is attached to the correct UPC.
- [ ] Rights are cleared.
- [ ] No pixelation or compression artifacts.
- [ ] No prohibited promotional text.
- [ ] No social handle, telephone number, URL, or QR code.
- [ ] No DSP branding.
- [ ] No template placeholders.
- [ ] Explicit marking is consistent with content.

## 4.4 Music video

Check:

- codec/container and resolution;
- frame rate and aspect ratio;
- audio specification;
- no slate, bars, countdown, or unexpected black frames;
- correct ISRC and linked sound recording;
- clean/explicit status;
- captions/subtitles where required;
- territory rights for every visual element;
- thumbnail/poster image;
- ownership of footage, choreography, actors’ likenesses, logos, and locations.

## 4.5 Lyrics

- Submit only authorized lyrics.
- Match the exact recording and language.
- Do not include chord notation, section labels, contributor credits, or promotional text unless the recipient permits them.
- Distinguish synced/timed lyrics from plain text.
- Apply the DSP’s punctuation, repetition, and background-vocal guidance.

---

# 5. Identifiers

## 5.1 ISRC

The **International Standard Recording Code** identifies a specific sound recording or music video. It does not identify the composition, artist, product, or current owner.

Rules:

- retain the same ISRC when the identical recording is reused on another release;
- assign a new ISRC when a materially different recording or creatively changed version requires one;
- never recycle an ISRC for unrelated audio;
- do not infer ownership from the registrant element;
- maintain an assignment register;
- validate format before delivery.

Common versions that may require different ISRCs include a newly recorded live version, remix, clean edit, instrumental, or materially changed master. Apply the current IFPI guidance to edge cases.

## 5.2 UPC, EAN, and GTIN

A product identifier identifies the release/product, not the individual recording.

- A new product configuration normally needs a distinct identifier.
- Reusing identical tracks in a new release does not mean reusing the old product code.
- Catalogue transfer should preserve the existing product code when continuity is intended and accepted.
- Do not duplicate one UPC across unrelated products.

## 5.3 Other identifiers

| Identifier | Identifies |
|---|---|
| ISWC | Musical work/composition |
| IPI/CAE | Interested party in rights-management systems |
| DPID | Party participating in DDEX message exchange |
| DSP artist ID | A platform-specific artist profile |
| Asset ID | A platform/distributor-specific content object |
| URI/URL | Platform resource location; may change |
| Proprietary release/track ID | Internal or partner-specific entity |

Never replace stable internal identifiers with consumer URLs. Store both.

---

# 6. Rights, ownership, and policies

## 6.1 Minimum rights verification

Before delivery, confirm rights for:

- master recording;
- musical composition and lyrics;
- samples and interpolations;
- beats and production elements;
- artwork and photography;
- music-video footage;
- featured performers;
- territories;
- term;
- distribution, monetization, download, streaming, and UGC uses;
- name, image, and likeness where needed.

## 6.2 High-risk content

Escalate before delivery:

- cover songs without the required licensing route;
- remixes without master and composition authorization;
- sampled recordings;
- karaoke, sound-alikes, tribute content, or impersonation;
- sped-up, slowed, reverbed, or looped versions created from third-party masters;
- DJ mixes and continuous mixes;
- public-domain compositions using protected recordings or arrangements;
- advertisements or branded songs;
- religious recitations and spoken-word recordings with disputed source ownership;
- generic audio, white noise, nature sounds, or functional content;
- AI-generated or AI-assisted content subject to platform disclosure rules;
- recordings already live through another distributor;
- suspiciously large or repetitive catalogue submissions.

## 6.3 UGC rights management

UGC systems may create references/fingerprints and claim matching user videos.

Only reference content that is:

- exclusively controlled for the claimed territories and term;
- sufficiently distinct for reliable matching;
- eligible under the platform’s policies;
- not built mainly from non-exclusive loops, production-library material, public-domain audio, or broadly licensed elements.

Maintain:

- reference eligibility decision;
- ownership territories;
- policy: monetize, track, or block;
- allowlists;
- conflict history;
- disputes and counterclaims;
- evidence and contract references;
- release/asset/ISRC relationships.

## 6.4 Artificial streaming and manipulation

Do not use or approve:

- guaranteed streams or playlist placement;
- bots, click farms, stream farms, or automated accounts;
- incentivized listening unrelated to genuine fan demand;
- repetitive self-streaming schemes;
- misleading advertising that drives non-voluntary playback;
- metadata designed to impersonate popular artists or capture searches.

Potential consequences include stream removal, royalty withholding, content removal, profile penalties, distributor penalties, or termination.

## 6.5 Fraud and impersonation controls

Red flags:

- artist name closely imitates a known artist;
- artwork contains a famous artist not credited or contracted;
- contributor names differ across documents;
- new provider requests urgent release without chain of title;
- metadata switches after approval;
- an existing ISRC points to different audio;
- multiple distributors claim the same release;
- contact uses temporary or unverifiable details;
- takedown request lacks authority.

Pause delivery and require evidence. Do not solve a rights dispute through metadata changes.

---

# 7. Release operations workflow

## 7.1 Recommended timeline

| Timing | Action |
|---|---|
| 4–6 weeks before release | Receive final assets, rights, campaign plan, target DSPs, and profile IDs |
| 3–4 weeks | Complete QC and deliver |
| 2–3 weeks | Resolve ingestion errors and verify mapping |
| At least 7 days before | Complete Spotify editorial pitch where eligible |
| 1–2 weeks | Confirm pre-save/pre-add links and platform pages where available |
| Release day | Verify availability, metadata, artist mapping, audio, and territories |
| 1–3 days after | Recheck delayed DSPs and log exceptions |
| Weekly/monthly | Reconcile catalogue, conflicts, statements, and open cases |

The lead time is an internal safety target, not a universal DSP promise.

## 7.2 Intake gate

Required before QC:

- final audio;
- final artwork;
- approved track order;
- full contributor names and roles;
- primary/featured/remixer roles;
- label and copyright lines;
- original and digital dates;
- ISRCs and product code;
- explicit status;
- territories;
- rights declaration;
- platform artist IDs;
- genre and language;
- editorial information;
- contact responsible for final approval.

## 7.3 Metadata QC

1. Compare intake form, contracts, audio filenames, artwork, and platform history.
2. Search the catalogue for duplicate ISRCs, UPCs, recordings, titles, and artist names.
3. Confirm artist IDs.
4. Validate dates and territories.
5. Check contributor-role completeness.
6. Check title/version formatting.
7. Confirm P-line and C-line.
8. Confirm explicit status and release type.
9. Record QC result and corrections.
10. Require final approval after material changes.

## 7.4 Delivery

- Select only contracted and suitable DSPs.
- Use the correct delivery profile.
- Preserve sender release and resource IDs.
- Record timestamp, recipient, batch/message ID, version, and operator.
- Capture acknowledgements and errors.
- Never edit the source package after delivery without creating a controlled revision.

## 7.5 Post-delivery verification

Verify:

- receipt/acknowledgement;
- ingestion state;
- release and track count;
- release date;
- territory availability;
- artist mapping;
- title and version;
- artwork;
- audio/version;
- explicit marker;
- copyright lines;
- label;
- lyrics and credits where supported;
- URLs and platform IDs.

## 7.6 Release-day checklist

- [ ] Product is live in priority territories.
- [ ] All tracks play.
- [ ] Correct profile(s) show the release.
- [ ] Track order is correct.
- [ ] Artwork is correct.
- [ ] Explicit labels are correct.
- [ ] No duplicate product was created.
- [ ] Smart link resolves.
- [ ] Editorial/marketing team is informed.
- [ ] Exceptions have owners and deadlines.

---

# 8. Updates, takedowns, and catalogue transfers

## 8.1 Updates

Use an update when the underlying release should remain the same and the recipient permits the field to change.

Examples:

- spelling correction;
- contributor addition;
- label/copyright correction;
- genre correction;
- artwork replacement permitted by policy;
- artist-ID mapping instruction;
- territory or deal change.

Do not assume every field can be changed. Audio replacement, primary artist changes, track-order changes, and product restructuring may require a new release or recipient approval.

### Update controls

- identify the exact UPC, ISRC, DSP URL, and internal ID;
- state current value and required value;
- explain reason;
- attach approval;
- assess identity/stream-continuity risk;
- deliver once;
- monitor all recipients;
- verify rather than repeatedly redelivering.

## 8.2 Takedowns

Types:

- full product;
- track/resource;
- territory-specific;
- time-limited rights expiry;
- rights or policy emergency;
- platform-specific.

Before takedown:

- verify authority and exact target;
- check contractual notice requirements;
- assess other versions and linked UGC assets;
- record reason;
- obtain approval;
- notify affected stakeholders;
- preserve evidence.

Emergency rights or legal matters may use an expedited process, but target verification remains mandatory.

## 8.3 Catalogue transfer

Goal: change distributor or rights administrator while preserving availability and identity.

Recommended sequence:

1. Inventory releases, tracks, IDs, metadata, audio, artwork, dates, and profile mapping.
2. Make the incoming delivery metadata and assets match the live catalogue.
3. Preserve UPCs and ISRCs where the same products and recordings continue.
4. Deliver through the incoming distributor.
5. Confirm matching/live status.
6. Only then instruct the outgoing distributor to remove its delivery.
7. Monitor duplicate and availability windows.
8. Reconcile platform IDs, UGC ownership, and statements.

Never guarantee zero disruption. Playlist placements, social sounds, URLs, reviews, and historical analytics may be affected if matching fails.

---

# 9. Artist mapping and profile management

## 9.1 Prevention

- collect platform artist URLs/IDs before delivery;
- distinguish new artist from existing artist;
- use canonical spelling;
- record aliases and script variations;
- include recipient artist IDs in delivery when supported;
- check collaborations and duplicate names;
- keep a central artist registry.

## 9.2 Wrong-profile correction packet

Include:

- DSP;
- incorrect release/track URL;
- incorrect artist-profile URL;
- correct artist-profile URL or “new profile required”;
- UPC;
- ISRC(s);
- artist name and role;
- distributor/label;
- release date;
- screenshot if helpful;
- requested action;
- evidence that the requester represents the artist or label.

## 9.3 Merge and separation

**Merge** profiles only when they represent the same artist identity.  
**Separate** when distinct artists share a name or catalogue has been mixed.

Before a merge:

- compare images, biographies, locations, genres, social links, and catalogue;
- obtain artist/label approval;
- list content that belongs and does not belong;
- evaluate whether each platform supports a merge or only content remapping.

## 9.4 Name changes

A name change is not merely a typo correction. Check:

- platform policy;
- full catalogue consistency;
- trademarks and identity;
- artist-profile access;
- social and marketing links;
- pending releases;
- featured appearances;
- whether a new profile will be created.

---

# 10. Editorial and release marketing

## 10.1 Editorial readiness

Prepare:

- concise release story;
- genre and subgenre;
- mood and culture;
- language and market;
- artist location/origin;
- collaborators;
- marketing plan;
- social content;
- press/radio/live activity;
- priority territories;
- clean artwork and profile;
- delivery well before the pitch deadline.

## 10.2 Editorial rules

- A pitch is not a guarantee.
- Never pay for supposed official editorial placement.
- Do not make unsupported claims.
- Select the strongest eligible focus track.
- Avoid changing the pitched track or release after submission.
- Keep pitches factual, specific, and audience-focused.

## 10.3 Profile activation

Before release:

- claim/verify artist tools;
- upload profile imagery and biography;
- confirm social links;
- configure team access with least privilege;
- enable two-factor authentication;
- prepare platform-native promotional assets;
- check upcoming content.

---

# 11. Royalties, statements, and analytics

## 11.1 No universal per-stream rate

DSP royalties are not normally a fixed amount per stream. Revenue can depend on:

- service and country;
- subscription tier;
- advertising revenue;
- user or market share;
- currency;
- taxes and deductions;
- recording agreement;
- distributor fee or commission;
- minimum track eligibility rules;
- fraud adjustments;
- reporting period and exchange rate.

## 11.2 Recording versus composition

A use may generate separate value for:

- **master/sound recording rights**; and
- **composition/publishing rights**.

Receiving master revenue from a distributor does not mean all publishing royalties have been collected.

## 11.3 Statement fields

Common fields:

- sales period;
- reporting period;
- DSP;
- territory;
- product and track;
- UPC and ISRC;
- artist and label;
- usage type;
- quantity;
- currency;
- gross amount;
- deductions;
- net amount;
- exchange rate;
- contract share;
- payable amount.

## 11.4 Reconciliation checks

- unknown ISRCs/UPCs;
- missing priority DSPs or months;
- duplicate lines;
- negative adjustments;
- unusual zero-value usage;
- currency conversion;
- tax/withholding;
- fraud deductions;
- territory anomalies;
- unmatched catalogue;
- catalogue delivered but never reported;
- reported content not owned.

---

# 12. Platform directory

## 12.1 Platform comparison

| Platform | Core model | Operator focus |
|---|---|---|
| Spotify | Subscription/ad-supported streaming | Metadata, mapping, Spotify for Artists, editorial pitch, fraud |
| Apple Music/iTunes | Streaming/download ecosystem | Style-guide compliance, credits, artist access, spatial audio |
| YouTube Music/YouTube | Streaming, video, UGC | Art Tracks, OAC, Content ID, ownership, claims |
| Amazon Music | Streaming and voice ecosystem | Mapping, artist tools, voice discovery, pitch |
| Deezer | Streaming | Artist mapping, Deezer for Creators, metadata |
| Anghami | MENA streaming | Arabic metadata, regional mapping, artist tools |
| TikTok | Short-form social/UGC | Sound availability, clips, artist linking, commercial-use limits |
| Meta | Facebook/Instagram social/UGC | Music library, Rights Manager, claims, allowlists |
| Snapchat | Social/AR/UGC | Sound-library availability, clips, regional availability |
| TIDAL | Streaming/high quality | Credits, mapping, high-quality audio |
| Qobuz | Streaming/download/high resolution | Audio provenance, high-resolution delivery |
| SoundCloud | Streaming/UGC/creator | Profile delivery, monetization, rights conflicts |
| Pandora | Radio/on-demand in supported market | Catalogue ingestion, artist tools, radio programming |
| Audiomack | Streaming, strong emerging-market use | Artist profiles, upload/distributor delivery, trending |
| Boomplay | Streaming, Africa focus | Territory reach, profiles, metadata |
| Yandex Music | Streaming, regional | Cyrillic/localization, mapping, availability |
| JioSaavn | Streaming, South Asia | localization, mapping, regional metadata |
| KKBOX | Streaming, East Asia | localization, territory and profile mapping |
| Tencent/NetEase services | China streaming ecosystem | local partner delivery, licensing, localization |
| Beatport | Electronic DJ store/streaming | exact genre/subgenre, label, mix/version, exclusivity |
| Traxsource | Electronic DJ download | genre, label, release strategy |

## 12.2 Spotify

### Delivery and metadata

- Music is normally delivered by a label or distributor.
- Spotify displays metadata supplied through that chain; corrections normally require a distributor update.
- Provide the intended Spotify artist ID to reduce mixed-artist mapping.
- Monitor upcoming releases in Spotify for Artists.

### Artist tools

Spotify for Artists supports profile management, team access, audience analytics, and eligible editorial pitches.

### Editorial

- Pitch an eligible unreleased focus track through Spotify for Artists.
- Spotify states that pitching at least seven days before release makes the pitched song eligible for the artist’s followers’ Release Radar.
- Only one unreleased track can normally be pitched at a time for an artist.

### Common issues

- release mapped to the wrong artist;
- upcoming release not visible;
- duplicate artist profile;
- metadata discrepancy;
- artificial-streaming warning;
- track/release held for review;
- loss of historical identity after redelivery;
- label-team access problem.

### Operator response

1. Verify the distributor delivery and artist ID.
2. Check upcoming/live content.
3. Submit the correct Spotify support route.
4. Avoid takedown/redelivery unless necessary.
5. Track URI, UPC, ISRC, case number, and before/after state.

Official: [Spotify metadata guidelines](https://support.spotify.com/us/artists/article/metadata-formatting-guidelines/), [pitching](https://support.spotify.com/us/artists/article/pitching-music-and-videos-to-spotify-playlist-editors/), [Spotify for Artists](https://support.spotify.com/us/article/spotify-for-artists/)

## 12.3 Apple Music and iTunes

### Delivery and metadata

- Labels generally deliver through an approved distributor or direct partner relationship.
- Apple communicates ingestion and asset problems through the delivery partner.
- Follow the current Apple Music Style Guide and delivery specification.
- Accurate contributor and role metadata supports credits and discovery.

### Artist tools

Apple Music for Artists supports profile access, analytics, imagery, lyrics-related workflows, promotion, and team roles.

### Special considerations

- Apple Music and the iTunes Store can have different product or commercial behavior.
- Shazam insights are integrated into the artist ecosystem.
- Lossless and Dolby Atmos require eligible technical delivery.
- Motion artwork and other enhanced assets have separate specifications.

### Common issues

- metadata/style-guide rejection;
- artist-page mapping;
- incorrect original release date;
- artwork rejection;
- contributor credits missing;
- Atmos/stereo mismatch;
- product available on one Apple surface but not another.

Official: [Apple Music metadata](https://artists.apple.com/support/1119-music-metadata), [distribution](https://artists.apple.com/support/1108-get-your-next-release-on-apple-music), [artist profile](https://artists.apple.com/support/3391-artist-content-profile), [cover art](https://artists.apple.com/support/1120-cover-art)

## 12.4 YouTube Music, YouTube, Art Tracks, and Content ID

### Objects to understand

| Object | Purpose |
|---|---|
| Art Track | Automatically generated audio release video |
| Sound recording asset | Rights-management object for a recording |
| Music video asset | Rights object for an official music video |
| Reference | Audio/video file used for matching |
| Claim | Assertion created when content matches or is manually claimed |
| Ownership | Territory-based share in an asset |
| Policy | Monetize, track, or block behavior |
| OAC | Official Artist Channel combining an artist’s YouTube presence |

### Content ID

YouTube scans uploads against eligible references. A matching rights holder can apply a policy subject to ownership and platform rules.

Operations must:

- prevent ineligible references;
- set correct territory ownership;
- handle conflicts quickly;
- maintain allowlists;
- review disputes and appeals based on evidence;
- avoid claiming content outside controlled rights;
- associate official videos correctly;
- monitor reference overlaps and invalid claims.

### Official Artist Channel

OAC eligibility and setup depend on YouTube’s current criteria and partner workflow. Use the exact channel ID and artist identity. Check that the artist has an eligible official channel and qualifying music delivery.

### Common issues

- Art Track missing;
- release on Topic channel but not OAC;
- incorrect artist mapping;
- Content ID asset has no active ownership;
- ownership conflict;
- reference overlap;
- official video not associated with recording;
- PGC video not claimable;
- claim released or excluded unexpectedly;
- channel-linking issue.

Official: [Content ID for music partners](https://support.google.com/youtube/answer/2822002), [YouTube DDEX feed](https://support.google.com/youtube/answer/3503737), [verify delivery](https://support.google.com/youtube/answer/6124382), [music aggregators](https://support.google.com/youtube/answer/9105565)

## 12.5 Amazon Music

### Operational focus

- deliver through the contracted label/distributor route;
- provide correct artist IDs and names;
- claim Amazon Music for Artists;
- check availability across relevant Amazon Music tiers and territories;
- consider voice-search discoverability: clean titles, canonical artist names, and accurate versions matter.

### Common issues

- wrong artist profile;
- duplicate profile;
- release unavailable in a territory or tier;
- image/profile update delay;
- analytics access;
- pitch or campaign-tool eligibility.

Official: [Amazon Music for Artists](https://artists.amazonmusic.com/)

## 12.6 Deezer

### Operational focus

- distributor delivery and update control;
- correct profile mapping;
- Deezer for Creators access;
- artist imagery and profile information;
- territory availability;
- metadata and duplicate-release checks;
- fraud and stream-integrity monitoring.

### Common issues

- mixed artist pages;
- profile claim/access;
- content missing after delivery;
- metadata correction delay;
- duplicate release;
- lyrics or credits supplied through a separate provider.

Official: [Deezer for Creators](https://creators.deezer.com/)

## 12.7 Anghami

### Operational focus

- Arabic and Latin artist-name consistency;
- correct Anghami artist profile ID;
- regional genre and language accuracy;
- Anghami for Artists/Creators access;
- MENA territory availability;
- local editorial planning;
- profile separation for same-name artists.

### Arabic metadata practices

- Keep a canonical Arabic spelling.
- Record approved Latin transliteration separately.
- Do not alternate forms randomly across releases.
- Verify Arabic character variants and spacing.
- Supply profile links when requesting content moves.

### Common issues

- another artist’s releases on the profile;
- a release mapped to a newly created duplicate page;
- search does not show the expected profile;
- artist access/verification;
- delayed or missing release;
- content live through two providers.

Official: [Anghami for Artists](https://artists.anghami.com/)

## 12.8 TikTok

### Music objects

A delivered recording may become a sound available for user creations. User-created “original sounds” can exist separately from the official delivered sound.

### Operational focus

- deliver the eligible track/clip through the contracted feed;
- verify sound title and artist;
- confirm start time/clip behavior according to partner capabilities;
- request linking/matching of original sounds only through supported processes;
- understand that business accounts may have different music access from personal accounts;
- distinguish consumer sound availability from rights-management reference status;
- monitor unauthorized, duplicate, or unavailable sounds.

### Common issues

- sound not visible;
- wrong artist/title;
- delivered sound and original sound are separate;
- only part of an album appears;
- sound unavailable for business use;
- muted videos;
- wrong clip start;
- duplicate sounds;
- rights conflict.

Operator evidence should include sound URL/ID, video examples, ISRC, UPC, territory, account type, screenshot, and desired action.

Official: [TikTok for Artists](https://artists.tiktok.com/)

## 12.9 Meta: Facebook and Instagram

### Two different operational areas

1. **Music-library delivery:** makes eligible music available in consumer music features.
2. **Rights management:** identifies matching content and applies rights policies for eligible partners.

Do not assume a release appearing in the music library means a Rights Manager reference is active, or vice versa.

### Operational focus

- verify availability on Facebook and Instagram;
- confirm artist/title;
- manage references, ownership, claims, disputes, and allowlists;
- exclude non-exclusive or unsafe reference material;
- distinguish organic music use from advertising/commercial use;
- document page/account/video IDs.

### Common issues

- official audio missing;
- Reel/story audio unavailable by territory or account type;
- original audio not linked;
- claim on an authorized client page;
- ownership conflict;
- reference rejected;
- release visible on one Meta app but not the other;
- usage blocked in advertising.

Official: [Meta Business Help Center](https://www.facebook.com/business/help)

## 12.10 Snapchat

### Operational focus

- confirm release delivery to Snap’s music catalogue;
- verify album/EP track completeness;
- check sound metadata and artist;
- distinguish release delivery from rights-enforcement functionality;
- verify territory and app availability;
- retain Snap sound links and IDs when accessible.

### Common issues

- only one track from an EP/album appears;
- sound missing;
- wrong title or artist;
- catalogue delay;
- regional restriction;
- clip behavior differs from other social DSPs.

Official: [Snap for Business](https://forbusiness.snapchat.com/)

## 12.11 TIDAL

Focus on:

- accurate credits;
- artist-profile mapping;
- high-quality and immersive-audio eligibility;
- artist-tool access;
- catalogue availability and version accuracy.

Official: [TIDAL Artist Home](https://artists.tidal.com/)

## 12.12 Qobuz

Focus on:

- genuine source resolution;
- high-resolution audio provenance;
- download and streaming rights;
- booklet or enhanced assets where supported;
- correct edition/version metadata;
- territory availability.

Official: [Qobuz](https://www.qobuz.com/)

## 12.13 SoundCloud

SoundCloud combines creator uploads, distributor deliveries, monetization, and UGC-like behavior. Confirm which supply route owns the canonical version.

Common issues:

- duplicate direct upload and delivered track;
- monetization conflict;
- profile mapping;
- takedown/copyright dispute;
- territories;
- replacement of audio or metadata.

Official: [SoundCloud Help Center](https://help.soundcloud.com/)

## 12.14 Pandora

Pandora operates in supported territories and combines radio-style and on-demand experiences. Focus on:

- catalogue delivery;
- artist mapping;
- profile tools;
- programming/submission opportunities;
- territory eligibility;
- correct recording and composition metadata.

Official: [Pandora AMP](https://www.ampplaybook.com/)

## 12.15 Audiomack and Boomplay

These platforms can be especially important for African and emerging-market audiences.

Focus on:

- canonical delivered version versus direct artist upload;
- profile claim and verification;
- territory and release timing;
- editorial/trending submissions;
- genre and language;
- duplicate content;
- analytics and statement reconciliation.

Official: [Audiomack Creator App](https://creators.audiomack.com/), [Boomplay](https://www.boomplay.com/)

## 12.16 Yandex Music

Focus on:

- contracted-territory availability;
- artist mapping;
- Cyrillic and Latin metadata;
- local-language titles;
- profile tools;
- monthly-listener interpretation;
- geopolitical, licensing, payment, and contractual restrictions.

Official: [Yandex Music](https://music.yandex.com/)

## 12.17 JioSaavn, KKBOX, Tencent, and NetEase

These services require strong regional localization and may be reached through specialized delivery partnerships.

Check:

- contracted service and territory;
- local partner;
- script/localization requirements;
- artist IDs;
- censorship or content restrictions;
- commercial model;
- reporting currency and delay;
- profile/editorial access;
- takedown route.

Official: [JioSaavn](https://www.jiosaavn.com/), [KKBOX](https://www.kkbox.com/), [Tencent Music](https://www.tencentmusic.com/), [NetEase Cloud Music](https://music.163.com/)

## 12.18 Beatport

Beatport is a specialist electronic-music service where metadata accuracy directly affects DJ discovery.

Focus on:

- supported electronic genre/subgenre;
- label;
- mix/version title;
- BPM and key where supplied;
- release exclusivity or preorder arrangements;
- territory and pricing;
- artist and label profiles;
- correct release date;
- high-quality audio.

Do not classify non-electronic material into an unrelated genre simply to gain delivery.

Official: [Beatport label support](https://greenroomsupport.beatport.com/hc/en-us/sections/4411779599892-Label-FAQ), [metadata quality standards](https://greenroomsupport.beatport.com/hc/en-us/articles/15738573756948-Metadata-Quality-Standards)

## 12.19 Traxsource

Focus on:

- house and electronic genre accuracy;
- label identity;
- artist mapping;
- version/mix naming;
- release strategy and promotional lead time;
- specialist-store suitability.

Official: [Traxsource](https://www.traxsource.com/)

---

# 13. Troubleshooting playbooks

## 13.1 Release missing on one DSP

1. Confirm that DSP was selected and contracted.
2. Check delivery acknowledgement and error message.
3. Validate start date, timezone, territory, and deal.
4. Search by UPC, ISRC, artist, and title.
5. Check whether the release was rejected, hidden, or under review.
6. Compare resource count and package.
7. Escalate with delivery ID and evidence.
8. Avoid duplicate redelivery while the first delivery is processing.

## 13.2 Only some tracks are live

Check:

- missing audio resource;
- track-level rights or territory;
- duplicate ISRC;
- policy rejection;
- explicit or title issue;
- track linked to another product;
- social platform supports only selected resources;
- ingestion still processing.

## 13.3 Wrong artist profile

1. Confirm intended primary/featured role.
2. Verify delivery contained the correct artist ID.
3. Capture wrong and correct URLs.
4. Check whether a new profile is actually required.
5. Submit mapping correction.
6. Update the internal artist registry.
7. Verify all tracks and territories after correction.

## 13.4 Duplicate release

Identify:

- same or different distributor;
- same UPC;
- same ISRCs;
- metadata/asset differences;
- active rights holder;
- desired canonical version.

Do not take down either version until ownership and continuity risks are clear.

## 13.5 Metadata update not reflected

1. Confirm the field is updateable.
2. Confirm update was sent to the exact live product.
3. Check acknowledgement.
4. Allow the contracted processing window.
5. Clear local cache/test another device only as a display check.
6. Escalate with old value, new value, timestamp, UPC, ISRC, URL, and screenshots.

## 13.6 Release held for review

- verify rights and identity documentation;
- check artificial-streaming or impersonation indicators;
- review metadata and artwork;
- avoid repeated changes;
- provide clear chain of title;
- record submission and case dates;
- communicate that approval timing is controlled by the platform.

## 13.7 UGC claim conflict

1. Identify asset, reference, claim, ownership territories, and claimant.
2. Determine whether conflict concerns master rights, composition, or both.
3. Check contract term and territory.
4. Compare reference files.
5. Pause aggressive enforcement where ownership is uncertain.
6. Contact the conflicting party/platform with evidence.
7. Record resolution and update ownership.

## 13.8 Social sound unavailable

Check:

- app and territory;
- account type;
- official sound versus original sound;
- track eligibility;
- delivery state;
- rights restriction;
- sound duration/clip;
- whether the release is live on audio DSPs but not the social feed;
- exact sound and video IDs.

## 13.9 Audio or artwork is wrong

Treat as high priority.

- Verify exact live object.
- Stop scheduled marketing if material.
- Decide whether update is supported.
- Obtain replacement approval.
- Assess whether a takedown/new delivery would break continuity.
- Send one controlled instruction.
- Verify every priority DSP.

## 13.10 Release date changed or missed

- confirm submitted date and timezone;
- inspect recipient deal dates;
- check late delivery/rejection;
- document who approved the change;
- do not backdate a new release deceptively;
- update campaign stakeholders;
- preserve original-release-date accuracy.

---

# 14. Escalation standards

## 14.1 Required evidence

Every DSP case should include:

- concise subject;
- DSP and issue type;
- urgency and business impact;
- artist;
- release and track title;
- UPC;
- ISRC(s);
- DSP URLs/IDs;
- expected result;
- actual result;
- territories;
- delivery/update/takedown date;
- delivery batch/message ID;
- screenshots or error text;
- previous case number;
- rights evidence where relevant.

## 14.2 Severity

| Severity | Definition | Example |
|---|---|---|
| P1 Critical | Rights, legal, security, or major live-release incident | Unauthorized release, fraudulent takedown, severe claim blocking |
| P2 High | Release-day or major catalogue impact | Priority release missing, wrong audio, entire album incomplete |
| P3 Normal | Material but limited issue | Wrong profile, credits, artwork update |
| P4 Low | Cosmetic, informational, or future improvement | Minor profile text or analytics question |

Do not mark every delayed request urgent. Clear severity improves trust and response quality.

## 14.3 Escalation subject format

`[Severity] [DSP] [Issue] — Artist — Release — UPC`

Example:

`[P2] Spotify Wrong Artist Mapping — Artist Name — Release Title — 123456789012`

## 14.4 Case log fields

- case ID;
- opened date;
- last follow-up;
- owner;
- DSP;
- issue category;
- identifiers;
- severity;
- status;
- next action;
- deadline;
- response;
- resolution;
- root cause;
- prevention action.

---

# 15. Operational controls and KPIs

## 15.1 Suggested KPIs

| KPI | Definition |
|---|---|
| First-pass QC rate | Releases passing QC without return ÷ releases reviewed |
| On-time delivery rate | Releases delivered by internal deadline ÷ planned releases |
| On-time live rate | Releases correctly live by release time ÷ planned releases |
| Metadata defect rate | Confirmed metadata issues ÷ delivered releases |
| Mapping accuracy | Correctly mapped artist products ÷ checked products |
| Mean time to resolve | Average time from case open to confirmed resolution |
| Takedown accuracy | Correct removals without over-removal ÷ takedowns |
| UGC conflict rate | Assets with ownership conflict ÷ active assets |
| Reference eligibility error rate | Ineligible references activated ÷ references reviewed |
| Catalogue match rate | Statement lines matched to catalogue ÷ statement lines |

## 15.2 Weekly review

- upcoming releases inside four weeks;
- QC failures and missing data;
- late acknowledgements;
- live verification exceptions;
- wrong-profile cases;
- takedowns and rights disputes;
- YouTube/Meta ownership conflicts;
- TikTok/Snap problematic deliveries;
- platform warnings and fraud notices;
- unresolved cases past SLA;
- statement/catalogue exceptions.

## 15.3 Access control

- use named accounts, not shared credentials;
- enforce two-factor authentication;
- apply least-privilege roles;
- remove former team members promptly;
- review access quarterly;
- keep an approval trail for sends, takedowns, ownership changes, and claims;
- never share codes or passwords in tickets.

## 15.4 Change management

Update this wiki when:

- a DSP changes its specification or policy;
- the distributor changes its workflow;
- a recurring incident reveals a missing control;
- new services are added;
- contract rights change;
- a platform tool launches or retires.

Record:

- date;
- section;
- change;
- source;
- editor;
- approval.

---

# 16. Templates

## 16.1 Release intake

```text
Label:
Artist:
Release title:
Release type:
Digital release date and timezone:
Original release date:
UPC/EAN:
Tracks and ISRCs:
Primary/featured artists:
DSP artist IDs:
Contributors and roles:
Language:
Genre:
Explicit status:
P-line:
C-line:
Territories:
Rights term:
DSP exclusions:
Editorial focus track:
Audio folder:
Artwork file:
Final approver:
Rights declaration attached: Yes/No
```

## 16.2 DSP issue request

```text
DSP:
Issue:
Severity:
Artist:
Release:
Track:
UPC:
ISRC:
DSP URL/ID:
Territory:
Delivery date:
Batch/message ID:
Expected:
Actual:
Requested action:
Evidence:
Previous case:
```

## 16.3 Wrong artist mapping

```text
Please move the release/track below from the incorrect artist profile to the
correct artist profile.

Release/track URL:
Incorrect artist profile:
Correct artist profile:
UPC:
ISRC:
Artist role:

Please also update the mapping to prevent future releases from being assigned
to the incorrect profile.
```

## 16.4 Rights verification

```text
Please verify and confirm the rights for the release(s) below before delivery.

Confirm:
1. Master ownership or exclusive licence
2. Composition/lyrics authorization
3. Sample, beat, remix, and artwork clearance
4. Authorized territories and term
5. UGC fingerprinting/claim eligibility

Release:
UPC:
ISRC(s):
Rights holder:
Supporting documents:
```

## 16.5 Takedown approval

```text
Target DSP(s):
Release/track:
UPC:
ISRC(s):
DSP URL(s):
Territory:
Reason:
Authority:
Urgency:
Impact reviewed:
Approved by:
Approval date:
```

## 16.6 Post-release report

```text
Release:
Release date:
Priority DSPs checked:
Correctly live:
Delayed/missing:
Mapping issues:
Metadata/asset issues:
Social sound status:
Cases opened:
Owner and next action:
Final status:
```

---

# 17. Glossary

| Term | Meaning |
|---|---|
| Acknowledgement | Recipient response confirming processing state or errors |
| Aggregator | Distributor combining content from multiple rights holders |
| Art Track | YouTube-generated video presenting a delivered recording |
| Asset | Platform object representing a recording, video, or other right |
| Catalogue transfer | Movement of content administration between distributors |
| Claim | Rights assertion against matched or identified content |
| C-line | Copyright notice generally associated with release-level materials |
| Content ID | YouTube’s eligible partner matching and rights-management system |
| Deal | Territory, dates, use types, and commercial availability instructions |
| DDEX | Standards organization for music-data exchange |
| DPID | DDEX Party Identifier |
| DSP | Digital Service Provider |
| ERN | Electronic Release Notification |
| Fingerprint/reference | File used by a recognition system to identify matches |
| GTIN | Global Trade Item Number |
| Ingestion | DSP processing of a delivery |
| IPI/CAE | Identifier for parties in rights-management systems |
| ISRC | Identifier for a specific sound recording or music video |
| ISWC | Identifier for a musical work |
| Metadata | Structured information describing content and rights context |
| OAC | Official Artist Channel on YouTube |
| Ownership conflict | Overlapping rights assertions in the same territory |
| P-line | Copyright notice associated with a sound recording |
| Profile mapping | Linking delivered content to the correct artist page |
| Reference overlap | Two references containing matching audio/video |
| Release Radar | Spotify personalized new-release playlist |
| Rights Manager | Meta rights-management tooling for eligible partners |
| SLA | Target response or resolution time |
| Takedown | Instruction to remove or end availability |
| UPC/EAN | Common product identifiers represented within the GTIN system |
| UGC | User-generated content |

---

# 18. Official references

## Standards

- [DDEX standards overview](https://kb.ddex.net/about-ddex-standards/ddex-standards)
- [DDEX Electronic Release Notification](https://kb.ddex.net/implementing-each-standard/electronic-release-notification-message-suite-%28ern%29/)
- [IFPI ISRC Handbook](https://isrc.ifpi.org/isrc-standard/isrc-handbook)
- [IFPI ISRC FAQ](https://isrc.ifpi.org/faqs)
- [GS1 barcodes and GTINs](https://www.gs1.org/standards/get-barcodes)

## Priority DSPs

- [Spotify for Artists Help](https://support.spotify.com/us/artists/)
- [Apple Music for Artists Support](https://artists.apple.com/support)
- [YouTube Music partner help](https://support.google.com/youtube/topic/3505067)
- [Amazon Music for Artists](https://artists.amazonmusic.com/)
- [Deezer for Creators](https://creators.deezer.com/)
- [Anghami for Artists](https://artists.anghami.com/)
- [TikTok for Artists](https://artists.tiktok.com/)
- [Meta Business Help](https://www.facebook.com/business/help)
- [Snap for Business](https://forbusiness.snapchat.com/)

## Specialist and regional services

- [TIDAL Artist Home](https://artists.tidal.com/)
- [SoundCloud Help](https://help.soundcloud.com/)
- [Pandora AMP Playbook](https://www.ampplaybook.com/)
- [Audiomack Creators](https://creators.audiomack.com/)
- [Beatport label support](https://greenroomsupport.beatport.com/)
- [Qobuz](https://www.qobuz.com/)
- [Boomplay](https://www.boomplay.com/)
- [Yandex Music](https://music.yandex.com/)
- [JioSaavn](https://www.jiosaavn.com/)
- [KKBOX](https://www.kkbox.com/)
- [Tencent Music Entertainment](https://www.tencentmusic.com/)
- [NetEase Cloud Music](https://music.163.com/)
- [Traxsource](https://www.traxsource.com/)

---

## Document-control note

This wiki provides operational guidance, not legal advice. Contractual rights, platform agreements, legal notices, and current recipient specifications take priority. Review high-risk rights matters with authorized legal or business-affairs personnel.

