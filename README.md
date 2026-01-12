# contact

Hosted photo management.

 - Static pages, rebuilt on additions
 - Metaphor: contact sheets (paper prints from filed negatives)
 - Each page a static web app. Minimal server support, all standby (AWS Lambda or similar)
 - Photos themselves are source of truth, metadata rewritten on changes. Originals remain unmodified. Server database only for exceptional items (Recently Viewed, Initial View, etc.) and caching (to avoid repeatedly parsing photo metadata).

## Client view

Preferences, or last seen, determine initial view - by browser cookie/local (or an exceptional server-side state item).

### Filedrawer

Broad top-level categorization. One EXIF field.

### Catalog

Photos by subject, intention, project, people, activity, event

### Timeline

Photos by dates - shot, acquired, modified, viewed. "Date Uncertain" is a bin here.

### Map

EXIF location-tagged photos, and a bin for no-location entries

### Galleries

Each is a selection of photos from any part of the collection, manually arranged and ordered. Just meeting expectations - 

## Server perspective

Intake procedure stores original photo and generates >=2 thumbnails. A small one is the source of truth: its EXIF data is metadata storage for the image. Dedup on input across the entire collection (perceptual hash of some sort). Then, converge: including new EXIF in the dataset, rebuild all affected contact sheets.

Converge operation is idempotent, but leans on a cache. Full rebuild operation ignores (rebuilds) the cache, and should always be a no-op when run on a fully converged installation.
