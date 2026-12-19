# media-upload: Choose by file access and HTTP capability

## Priority: CRITICAL

## If you have the file and can send an HTTP PUT

Use direct upload even if the host renders widgets. Do not open or automate a
browser, ask the user to reselect the file, or paste file bytes into chat.

1. Compute the file size and SHA-256 locally. Pass the digest as 64 hex
   characters. For example, with the digest replaced by the file's actual hash:

   ```json
   {"upload_mode":"direct","kind":"video","mime_type":"video/mp4","byte_size":206359038,"sha256":"<your file SHA-256 hex>"}
   ```

2. Call `media_upload`. If `existing: true`, reuse the returned `id` and skip
   the PUT. Otherwise stream raw bytes once to `url` with method `PUT` and
   exactly the returned `headers`, including the checksum and conditional
   headers. No multipart form, base64 payload, ViewPrinter bearer token or
   separate confirmation call. Keep the signed URL private. Never echo it
   to the user, publish it, or put it in logs.
3. Call `media_list` with `{"media_id":"<id>"}`. Check `upload_status` is
   `recorded`, the byte count and digest match, and `ready_for_scheduling` is
   true. For a source asset check the purpose and hash instead.
   Keep protected sources intact. Destination rules and approval still apply.
4. Reuse the same ID in `posts_save.media_ids` across all approved destinations.

## Retries

The direct URL lasts 15 minutes. The single PUT supports up to 2 GiB.
After an interruption or HTTP 409/412, verify by ID first. If still
`pending_or_unknown`, retry verification briefly, then request a fresh URL
with the same SHA-256 and restart the PUT. A completed object cannot be
overwritten. Correct invalid bytes or a checksum mismatch before retrying.
If the connector does not advertise `upload_mode`, refresh its tools or
reconnect. A page is never a PUT URL.

## When a person must select the file

Call `media_upload` with no arguments or `{"upload_mode":"interactive"}`.
Use the widget for one video or up to ten photos. Where no picker appears,
give the person `upload_page` privately. It works across devices for one hour.
Wait for the IDs and verify them before attaching. Omitted mode or `auto`
keeps the legacy client defaults. Use an explicit mode when you know the intent.

## Web links and batches

For a public HTTPS file, pass `from_url` alone instead of direct mode. A
`fetching` result means the import is in progress. Verify by ID. For up to
50 files put each file's mode and fields inside its own `items` entry and
match results in order.

## Descriptions and source files

**Describe it** once it has landed: `media_save` with its `id` (or `items`, up to
   50) and `description`, `tags` and `metadata`. An upload you PUT can't carry them.
   Keep `metadata.provider` to a short provider name of at most 40 characters;
   the server enforces this even when the tool description omits the limit. Put
   detailed production lineage in the description, model field and source record.
   A file that came back `existing: true` already has its own description and tags:
   `media_save` replaces them, so leave it alone unless the user asks.

Keep checksums on archival copies too. An upload without `sha256` can remain null in `media_list`; dimensions and a successful PUT alone do not prove which bytes are stored. Check `existing: true` purpose before treating a posting file as protected storage. Never change a file used by queued posts merely to satisfy an archive check.

Checksum deduplication can return a file with a different purpose from the one requested, in either direction. A `source` reservation that returns a `library` file is not a protected-source receipt; a `library` reservation that returns a `source` file is not publishable. Check `media_list` by the returned ID before accepting either handoff. Preserve existing queued library objects and protected source objects. When publishing an approved finished source, use its existing download URL with `from_url` and `purpose: library` to create a publication copy, then verify the returned library purpose and matching checksum before scheduling. Do not change raw source material into publishable content merely to clear an error. Keep the local master until the intended copy is verified. Do not repeatedly reserve the same checksum expecting a different purpose.

**Source material.** `purpose: source` keeps raw material to find and reuse —
generated takes, recordings, sound effects, saved memes. It is listed only by
`media_list` with `purpose: source`, never posted or used by a campaign as it is,
and `media_delete` can't remove it. The default, `library`, is a file to post. The
content-production archive prepares these uploads; see its
[guide](../../../content-production/references/archive.md#keep-originals-in-viewprinter-too).

**A file already on the web**, such as a model's output link: pass `from_url`, with
`description`, `tags`, `metadata` and `purpose`, instead of uploading. ViewPrinter
fetches it, answering `fetching: true`, and records it within minutes; check with
`media_list` and `media_id`.

If a flow is interrupted after a successful PUT, use the id you already have —
do not start a new upload.

## Deleting media

`media_delete` erases the stored file and its bytes. Nothing restores it, and a pending
post that uses the file loses its media. Source material can't be deleted this way.

- Delete only files the user named in this conversation, or confirmed by name after you
  listed them. Never delete to tidy up, to free space, or because a file looks unused.
- Before deleting, check `posts_list` for scheduled and draft posts that use the file and
  name them. Deleting a file one of those posts uses needs its own yes.
- Report exactly which files were deleted.

## Context

- Size and type are read back from storage rather than trusted from what you
  claimed.
- A posting request can also report unknown media when the exact ID exists as
  `purpose: source`. Check the returned purpose before assuming ingestion failed;
  an approved finished source needs a verified library copy before publishing.
- Unknown media or `not_found` after a successful PUT can mean storage has not
  recorded the file yet; it does not prove the upload failed. Keep the HTTP receipt
  and original id, then recheck `media_list` after a short delay.
  If a batch metadata save still lists that id in `not_found`, a single-id
  `media_save` is a bounded retry using the same file, not a new upload. Verify the
  resulting hash before posting. If it remains absent, tell the user, with the id and
  timestamps, rather than repeatedly uploading duplicate files.
- Pass `sha256` so a file the workspace already holds is never uploaded twice.
  `media_list` finds files by what they are — `search`, `tags`, `kind`, `purpose` —
  and each comes with a `url` to download it from. Ask for that link when you need
  the file; don't keep it.
