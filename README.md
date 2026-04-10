# BC GDrive PhotoTagger

BlueCrane Google Drive Photo Tag and Export Tool — a Google Apps Script web app for organizing, tagging, cropping, and bulk-exporting images optimized for WordPress websites.

## What it does

- **Browse** a Google Drive folder of images in a grid UI
- **Tag** photos by WordPress section (Hero, Feature, About, Services, Gallery, etc.) and content type
- **Crop** with aspect ratio presets matching common WP layout needs
- **Bulk export** to multiple sizes and formats (WebP, AVIF, JPEG, PNG) with compression controls
- **Rename** files with token-based naming patterns (`{category}-{n}-{preset}.webp`)
- Export as **ZIP download** or save back to **Google Drive**

## WordPress-Optimized Presets

| Preset | Dimensions | Use Case |
|--------|-----------|----------|
| WP Hero / BG | 2560x1440 | Full-width hero sections |
| WP Banner | 1920x1080 | Page banners |
| Featured Image | 1200x675 | Post featured images |
| Card / Blog Thumb | 800x533 | Blog cards, archive grids |
| Square | 800x800 | Team photos, grid layouts |
| WP Thumbnail | 300x300 | WordPress thumbnail size |
| Portrait | 600x800 | Vertical layouts |
| Open Graph | 1200x630 | Social sharing meta images |
| Mobile Hero | 750x1334 | Mobile-first hero sections |

## Setup

This is a Google Apps Script project. The `index.html` file is the client-side UI served by `google.script.run`.

### Required server-side functions (Code.gs)

- `getFolderContents(folderUrl)` — list images in a Drive folder
- `loadImageBase64(fileId)` — return full-res image as data URL
- `savePhotoMeta(fileId, meta)` — persist tags/status/notes/crop data
- `saveBulkMeta(updates)` — batch save metadata
- `ensureOutputFolder(parentId, name)` — create output subfolder
- `saveBatchToDrive(folderId, batch)` — save processed images to Drive

## Origin

Adapted from a client-specific building photo organizer (NatMar). Generalized for WordPress photo preparation workflows.
