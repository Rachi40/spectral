Title: Leave NaN and masked pixels out of the color stretch
Repository: spectralpython/spectral, into develop
Branch: fix/stretch-nan-mask

---

`get_rgb` (and so `imshow` and `save_rgb`) computes the limits of the color stretch from pixels that are not displayed:

- **NaN pixels:** `get_histogram_cdf_points` sorts the values, and NaN sorts last, so the upper limit is NaN. With 15% NaN pixels, the whole RGB image becomes NaN and the display is blank.
- **Masked pixels:** the `mask` keyword only paints the background color. The masked values still set the limits. If the masked pixels are 1000 and the others are between 0 and 1, the visible pixels come out at 0.001 or less, which is black. Passing `ignore=1000` instead gives the full range.

`get_histogram_cdf_points` now leaves out NaN values, unless there are no others, and `get_rgb_meta` passes it the mask. The function already had a `mask` parameter, but nothing used it. If one band holds only NaN, the common limits come from the other bands. If every pixel is masked, the limits come from all pixels, as before, and the image shows only the background.

Images without NaN and without a mask look the same as before.

The new tests in `test_graphics.py` cover NaN pixels, an all-NaN band, and masks with each kind of stretch. Five of them fail on `develop`. I ran `test_graphics.py`, and the tests in `test_spymath.py` that don't need the sample data.

Assisted by Claude Code
