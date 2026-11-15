# FTP Client integration

[Home](Home) · [Integrations](Integrations)

FTP Client can supply a JSON list of file paths for JSON Handler to loop over.
The connection is optional: JSON Handler also works with other supplied JSON
text. It does not fetch FTP files itself.

## Set up and test

1. Install FTP Client and [verify a small folder](https://github.com/Qluster-IT/nl.qluster-it.FtpClient/wiki/Getting-Started).
2. Follow [FTP file lists](Integrations#ftp-file-lists) and the
   [folder-image example](https://github.com/Qluster-IT/nl.qluster-it.FtpClient/wiki/Examples#process-several-ftp-images).
3. Connect **Files (JSON)** to the loop starter's **Collection**.
4. In the matching receiver, connect **Item as text** to the FTP action's path
   input and check one known item.

Use the same loop name, preserve item paths and handle unsuitable files.
The optional camera display additionally uses
[Device Capabilities](https://github.com/Qluster-IT/nl.qluster-it.DeviceCapabilities/wiki/AVD-Camera-Fields#example-display-images-from-an-ftp-folder).
Rapid image updates do not automatically create a timed slideshow.
