1. What does a SHA-256 digest represent in an upload workflow?
2. How does comparing file contents differ from comparing filenames?
3. Why might visually identical PDFs have different digests?
4. How would you calculate a digest for a large upload without buffering the whole file?
5. How would you verify that different read chunk sizes produce the same result?
6. How would you scope duplicate detection to one organization?
7. How would you decide whether a duplicate upload should create a new document reference?
8. What should happen when two identical uploads finish simultaneously?
9. Why should an incomplete upload remain outside the deduplication index?
10. How would you handle a missing storage object for an existing digest?
11. When should the underlying file be removed if several document records reference it?
12. How would you distinguish an unchanged file from a changed extraction configuration?
