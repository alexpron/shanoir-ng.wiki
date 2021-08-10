MR Spectroscopy DICOM series are supported by Shanoir-NG.

Currently the serie preview during the import process (2. Select Series) does not work,
as MR Spectroscopy DICOM files do not contain the typical PixelData tag, with the binary
image information, but contain a special tag: **SpectroscopyData (5600,0020)** with the image.
Our current viewer Papaya does, as integrated today, not seem to support these kind of files.
But import and download of MR Spectroscopy are possible, even if the preview in dataset details
will not work for the same reasons.