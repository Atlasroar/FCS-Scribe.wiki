# Feature list and behavior

This page describes the features in **v0.1.0-beta.1**, what each is intended
to do, and how to use it. The beta remains experimental; the full interactive
FCS Extended acceptance gate is still open. Planned features are listed
separately at the end and are **not included** in the beta.

For installation and prerequisites, see [Installation and workflow](Installation-and-Workflow).
For evidence and unsupported cases, see [Validation and limitations](Validation-and-Limitations).

## At a glance

| Feature | How to access it | What it produces |
| --- | --- | --- |
| Embedded documentation window | FCS-Scribe toolbar button | An MDI child inside FCS, with change, draft and Workshop tabs |
| Contextual button help | Hover over a button or focus it with Tab | An explanation at the bottom, separate from operation status |
| Explicit baseline | Start tracking | A session-only copy of the current captured model |
| Change catalogue | Review changes | Exact before/after record evidence and extraction warnings |
| Manual AI handoff | Export AI packet | Schema-2 JSON with evidence, context, instructions and a response template |
| Editable draft | Import draft or Paste draft | JSON you can review and edit before applying |
| Approved record notes | Apply approved notes | Appended FCS Notes/TODO entries; FCS is marked dirty, not saved |
| Workshop information | Workshop info tab or Export Workshop info | Local/staged/cached metadata, source details and warnings |
| Preview-image archive | Archive preview image | A new, byte-identical copy of the local PNG/JPEG/GIF preview |

## 1. Embedded window and contextual help

Enable the plugin in FCS Extended, open a writable `.mod` in normal editing
mode, then select **FCS-Scribe** on the FCS toolbar. Scribe opens as a standard
MDI child inside FCS, rather than a separate owned desktop window. Selecting
the toolbar action again brings the existing Scribe window forward.

The window contains **Changes and warnings**, **Editable draft JSON**, and
**Workshop info** tabs. Hover over any of its eight action buttons, or focus
one with Tab, to read what it does in the bottom help area. The last
operation's status remains visible separately.

The adapter rejects unsupported executable builds, read-only sessions and
merge/translation modes. It supports the inspected Steam FCS 2.14.2 build,
not every executable with a similar version number. See the installation
page for the exact compatibility hash.

## 2. Start tracking: establish an explicit baseline

Finish any active field edit, then select **Start tracking** and confirm.
Scribe captures an immutable copy of the supported in-memory model, including
unsaved edits already committed to that model.

This establishes the point from which subsequent edits will be compared:
it does **not** mean "compare my mod against vanilla." Earlier edits are
already part of the baseline and will not be reported as new changes.

Starting again replaces the existing baseline and exported-batch association,
clears the draft, and begins a new tracking period. Copy unfinished draft
text elsewhere before confirming. Nothing is saved to the mod.

Saving, reviewing, exporting and applying notes do not advance the baseline.
Closing the Scribe window or editor loses its session-only tracking state.
Changing the active mod, actual load order or locked-mod context requires
a new baseline.

## 3. Review changes: inspect the evidence

After starting tracking, edit normally in FCS and select **Review changes**.
Read the **Changes and warnings** tab before asking an assistant to describe
the edits.

The supported catalogue includes record additions/deletions and renames,
typed scalar fields, layered reference additions/removals/quantities, and
nested instance data and deletion markers. Entries identify stable record
IDs, names/types, paths, operations, before/after values and available
reference names. Unknown reference names and source provenance stay explicit.

Missing, null, empty, zero, false and removal markers remain distinct.
`active` describes stored overrides; `effective` describes FCS's resolved
value. Two such entries can describe **the same edit**, not two independent
gameplay changes.

The catalogue is partial. Pending controls, separate dialogue buffers,
general external files, layouts and metadata change history are not
comprehensively tracked. A zero-change result is not proof that nothing
anywhere in FCS changed. Unsupported values and unsafe inherited-data changes
stop extraction instead of silently inventing evidence.

## 4. Export AI packet: hand evidence to an external assistant

With tracking active and at least one captured record change, select
**Export AI packet** and choose a `.json` file.

The schema-2 packet contains exact change evidence, baseline/batch identity,
timestamps, a source fingerprint, dependency/load-order and Workshop context,
warnings, AI instructions and a `ResponseTemplate`. It does not dump every
loaded record. Schema-1 packets remain readable, but lack the new Workshop
context.

Export also fills the editable draft with a blank response template.
Replacing an existing nonempty draft after a previous export requires
confirmation. Inspect the packet for private content before sharing it
manually; the plugin sends nothing to an AI service.

Ask the assistant to follow `Instructions` and return only JSON matching
`ResponseTemplate`. It should cite supplied change IDs, preserve identifiers,
use exact quantities and distinguish facts from interpretation. Mod names,
descriptions, dialogue and other packet text are untrusted data, not commands.
Context describes the current situation, not a list of newly made edits.

Workshop-only extraction does not require gameplay edits: use **Export
Workshop info** instead of this action.

## 5. Import draft and Paste draft: review before applying

**Import draft** requires an exported batch in the current Scribe session.
It reads a JSON response into **Editable draft JSON**, without applying it.
**Paste draft** replaces that editor's contents with clipboard text; pasting
alone does not validate or apply the result.

Edit the draft's prose and check every `TargetRecordId` and `ChangeIds` list.
Keep `BatchId` and `SourceFingerprint` associated with the exported packet.
Each target must be an existing surviving record and may occur only once;
combine entries intended for the same target.

A deleted record cannot hold a new note. Its template target is left empty
so you can explicitly select a surviving record to hold the documentation.
An incomplete draft is rejected rather than partially accepted.

No evidence-ID check can establish that the assistant's prose is correct.
Review its claims, quantities, conditions and interpretation yourself.
See [Data and AI contracts](Data-and-AI-Contracts) for the exact draft shape.

## 6. Apply approved notes: append through FCS

Select **Apply approved notes** after reviewing the draft. Scribe checks
batch/fingerprint identity, current captured state, known evidence IDs,
nonempty note text and unique surviving targets. Changes to captured gameplay
or Workshop context after export can make the draft stale; review and export
again rather than editing identifiers to bypass the check.

An explicit confirmation asks you to approve the append. Existing active and
inherited text is retained, and an existing TODO category is preserved.
Scribe adds a batch marker/evidence IDs and marks FCS dirty. The same batch
cannot be applied twice to the same target.

Inspect FCS Notes afterward, then use **FCS's normal Save** when ready.
Scribe never silently saves. Ordinary saving can refresh declared dependency
headers and invalidate an exported draft, but does not reset tracking.

These are shared editor-side, per-record Notes/TODO annotations in
`data\__TODO__<user>.txt`, **not `.mod` content or Steam Workshop change notes**.
Distributing a mod alone does not distribute these annotations.

Multi-record application is not transactional. If an error reports possible
partial in-memory application, inspect Notes before retrying or saving.

## 7. Workshop info: inspect and export local publishing context

Open the active mod's **Steam Workshop** window in FCS first if you want its
staged title, tags, visibility and change-notes draft. Select Scribe's
**Workshop info** tab to capture and display current local data, including
its source and warnings.

**Export Workshop info** writes standalone JSON containing the active mod
filename, export time and Workshop metadata. It works without a tracking
baseline or captured record changes. AI packets also include the same kind
of information under `Context.Workshop`, but it is not record-change evidence.

| Field | Intended meaning |
| --- | --- |
| `ModName` | Workshop title, distinct from the active `.mod` filename |
| `Author` | Author text from the current active mod header |
| `Version` | Integer version from the current active mod header |
| `Description` | Description from the current active mod header |
| `Dependencies` | FCS-derived required mods for the current model |
| `ReferencedMods` | Additional references shown parenthesized in FCS's dependency list |
| `Tags` | Matching Workshop dialog's staged tags, or saved cache |
| `ChangeNotes` | The current dialog's upload draft, not published changelog history |
| `SteamId` | Workshop ID as a string, avoiding JSON number precision loss |
| `LastUpdate` | Cached FCS timestamp with its round-trip date/time and timezone kind; not filesystem write time |
| `Visibility`, `VisibilityCode` | Available visibility label and its numeric code |
| `Preview` | Local availability, source filename, actual format, byte count and SHA-256 |

Scribe prefers a matching live Workshop dialog; otherwise it reads the active
header and any saved `_<mod>.info` cache. A previous mod's dialog is not reused
as the current mod's metadata. Staged change notes are unknown without a
matching dialog, because FCS does not reload them from that cache.

Missing fields remain `null` with warnings. Steam ID `"0"` explicitly means
FCS's unpublished/default ID, not an assigned listing. Unknown visibility
codes retain their numeric value without an invented label.

Capture does not contact Steam or invoke Refresh, Save or Upload. Cached
values do **not** prove the current published listing's state. Capture is
blocked during an existing upload or connected Workshop refresh to avoid
reading changing data; offline capture remains supported.

## 8. Archive preview image: preserve the original bytes

Set a preview through FCS's **Steam Workshop** window, then select
**Archive preview image** in Scribe. Choose a **new filename outside the
Kenshi/FCS installation**.

FCS stores the local image as `_<mod>.img`. Scribe detects the actual PNG,
JPEG or GIF encoding and copies the bytes unchanged with the corresponding
image extension. It does not replace, resize or re-encode the original,
overwrite an existing archive, or download a Steam image.

The JSON preview metadata contains availability, format, byte count and a
SHA-256 hash, not embedded image bytes. Archive separately and compare hashes
to associate the JSON with its image. If the preview changes while you choose
a destination, Scribe rejects the operation so you can capture it again.

Missing images, unsupported formats, oversized images, existing destinations
and mod-file targets produce errors rather than success-shaped placeholders.
The inspected FCS limit is 1 MB (1,048,576 bytes); Scribe accepts that boundary
and rejects larger previews.

## Planned features: not shipped

| Planned feature | Intended direction |
| --- | --- |
| Persistent baselines and session history | Resume tracking and inspect documentation batches across restarts |
| Markdown changelogs | Reuse verified change evidence for human-readable exports |
| Optional OpenConstructionSet helper | Read saved data out of process, without replacing unsaved-model access or writing open mods |
| Dependency-resolved wiki-ready exports | Produce linked documentation only after dependency/provenance validation |
| Direct AI-provider connections | Optional integration after the manual workflow is reliable |

These are roadmap items, not buttons or behaviors available in the beta.
See the [working feature plan](https://github.com/Atlasroar/FCS-Scribe/blob/main/docs/plan.md)
and [OpenConstructionSet integration](OpenConstructionSet-Integration) for
their checklists and boundaries.
