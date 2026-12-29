# KUROOBI book

The opening book for [KUROOBI](https://github.com/htz/kuroobi), a reversi
(Othello) engine. Each release holds the book and a `manifest.json` with
its size, SHA-256 and number of positions.

Every position and value in it comes from KUROOBI's own search, from the
starting position on; no other book or game collection went into it.

The app downloads it itself (Settings → Engine). To use it by hand, choose
the downloaded file as the book there.

Versions are `<format>.<release>`: a build reads one format and takes the
newest release of it. The numbers are the book's own, apart from the
weights'.
