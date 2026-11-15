# Device Capabilities integration

[Home](Home) · [FTP Client](App-FTP-Client)

Device Capabilities can optionally display the image selected by a JSON
Handler collection loop. It provides the Advanced Virtual Device (AVD)
Camera field; JSON Handler supplies each path, not the image itself.

## Set up and test

1. Make [the FTP file-list loop](App-FTP-Client) work with known image files.
2. Create [an AVD Camera field](https://github.com/Qluster-IT/nl.qluster-it.DeviceCapabilities/wiki/AVD-Camera-Fields).
3. Follow [the complete folder-image walkthrough](https://github.com/Qluster-IT/nl.qluster-it.DeviceCapabilities/wiki/AVD-Camera-Fields#example-display-images-from-an-ftp-folder).
4. Send **Item as text** to FTP Client's image action, then pass its **Image**
   token to the AVD's **Set Camera Image** action.
5. Test with a few suitable image paths and check the display.

A text path is not an image token. Each update replaces the displayed image,
and the loop does not automatically add slideshow timing. Disable periodic
URL refresh when Flow-supplied images should be the only source.
