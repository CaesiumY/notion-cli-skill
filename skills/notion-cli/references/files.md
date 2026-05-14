# File Uploads

Use this reference for `ntn files` workflows and attaching uploaded files to Notion content.

## Upload Local Files

`ntn files create` reads file bytes from stdin:

```bash
ntn files create < ./photo.png
ntn files create --json < ./photo.png
```

For scripts, `--plain` returns tab-separated fields with the upload ID first:

```bash
FILE_UPLOAD_ID=$(ntn files create --plain < ./photo.png | cut -f1)
```

If stdin does not preserve file metadata, pass filename or content type:

```bash
generate-report --format pdf \
  | ntn files create \
      --filename weekly-report.pdf \
      --content-type application/pdf
```

## Import External URLs

Use this only for public HTTPS URLs:

```bash
FILE_UPLOAD_ID=$(ntn files create --plain \
  --external-url https://example.com/photo.png \
  --filename photo.png \
  | cut -f1)
```

External URL imports are asynchronous. Check status before attaching:

```bash
ntn files get "$FILE_UPLOAD_ID"
```

Wait until the status is `uploaded`. If it becomes `failed`, create a new upload after fixing the URL, type, or size issue.

## Attach Uploaded Files

Uploading does not attach the file anywhere. Use the returned upload ID in a Notion API request.

Append an image block:

```bash
FILE_UPLOAD_ID=$(ntn files create --plain < ./photo.png | cut -f1)
ntn api "v1/blocks/$PAGE_ID/children" -X PATCH \
  children[0][type]=image \
  children[0][image][type]=file_upload \
  children[0][image][file_upload][id]="$FILE_UPLOAD_ID"
```

Append a generic file block:

```bash
FILE_UPLOAD_ID=$(ntn files create --plain < ./contract.pdf | cut -f1)
ntn api "v1/blocks/$PAGE_ID/children" -X PATCH \
  children[0][type]=file \
  children[0][file][type]=file_upload \
  children[0][file][file_upload][id]="$FILE_UPLOAD_ID"
```

Attach to a files property:

```bash
FILE_UPLOAD_ID=$(ntn files create --plain < ./contract.pdf | cut -f1)
ntn api "v1/pages/$PAGE_ID" -X PATCH \
  properties[Attachments][files][0][type]=file_upload \
  properties[Attachments][files][0][file_upload][id]="$FILE_UPLOAD_ID" \
  properties[Attachments][files][0][name]=contract.pdf
```

Replace `Attachments` with the target property name.

## Inspect Uploads

```bash
ntn files list
ntn files list --json
ntn files get <upload-id>
ntn files get <upload-id> --plain
```

If the first page from `ntn files list` is not enough, use the API directly with cursor query params:

```bash
ntn api v1/file_uploads start_cursor=="$NEXT_CURSOR"
```

## Lower-Level Multipart

Prefer `ntn files create` for normal uploads. Use `ntn api --file` only when lower-level multipart control is needed:

```bash
ntn api "v1/file_uploads/$FILE_UPLOAD_ID/send" \
  --file ./chunk.bin \
  part_number=1
```

## Safety

Confirm that the upload status is `uploaded`, the file type is valid for the target block or property, and the upload has not expired. Avoid uploading private local files unless the user explicitly requested that file.
