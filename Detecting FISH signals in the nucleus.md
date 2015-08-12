Once a population of nuclei has been imported (either by a new analysis or loading an existing dataset), an attempt can be made to find nuclear signals.

Right click the population of nuclei in the populations panel and select 'Add nuclear signal'.

![starting_nuclear_signal.png](https://bitbucket.org/repo/eA585a/images/2468153031-starting_nuclear_signal.png)

**Detection settings**

![new_signal_detection.png](https://bitbucket.org/repo/eA585a/images/1003168372-new_signal_detection.png)

As with the nucleus detection, there are parameters to determine what is a signal and what is noise.

*Channel:* the RGB channel to search (default is greyscale).

*Signal threshold:* the pixels must be equal to or brighter than this to be counted

*Min signal size:* signals must have an area in pixels greater than this

*Max signal fraction:* the signal cannot be larger than this fraction of the nucleus

*Min and max circ:* circularity measures (see nucleus detection). Default is to accept anything.

*Group name:* the name of the probe or whatever identifier you like. If it is left blank, you will be asked to provide one. If the name is already taken by a previous signal detection, you will be asked to provide another name.

*Threshold type:* Forward takes all objects with pixels over the threshold, meeting the size requirements. If there is a lot of bright background, it can mistake this for signal. Reverse starts with the brightest pixels (intensity 255), and tries to detect objects meeting size and shape criteria. If it fails, it looks at pixels with intensity 254 or above. This recurses until either a signal is found, or the signal threshold is reached.

After clicking OK, you are asked to choose a folder of images with the signals. **The images must have the same names as the DAPI images from which the nuclei were originally found.** IE, if a nucleus came from an image named 'P22.tif', the signal must also be in an image named 'P22.tif'

![new_signal_choose_folder.png](https://bitbucket.org/repo/eA585a/images/3779834935-new_signal_choose_folder.png)

After the signal detection has run, the resulting populations are displayed in the populations panel. New child populations are created for the nuclei with signals in the channel, and for nuclei without signals in the channel.

![new_signals_detected.png](https://bitbucket.org/repo/eA585a/images/2682209954-new_signals_detected.png)


 