Title: Prevent integer overflow when initializing kmeans clusters
Repository: spectralpython/spectral, into develop
Branch: fix/kmeans-integer-overflow

---

Without `start_clusters`, `kmeans_ndarray` places the first cluster centers along the diagonal of the bounding box of the data. It computes `boxMax - boxMin` in the dtype of the image, which overflows for `int16` data that spans more than 32767. That is common for scenes with a fill value like -9999.

For example, I clustered an `int16` image with five well separated groups (means -9999, 1000, 8000, 15000 and 24000) with `nclusters=5`:

| dtype | clusters in the result |
|---|---|
| `int16` | 1 |
| the same data as `float64` | 5 |

The overflow makes the step between the centers negative, so the other centers land far below the data and every pixel goes to the first one.

The bounding box is now converted to float first, as the version for `SpyFile` images in the same module already does.

The new test in `test_clustering.py` fails on `develop`. I ran that file, and all 30 tests pass.

Assisted by Claude Code
