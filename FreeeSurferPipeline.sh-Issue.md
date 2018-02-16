ERROR: 

(standard_in) 2: comparison in expression
dyld: Library not loaded: /opt/X11/lib/libGLU.1.dylib
  Referenced from: /Applications/Preprocessing/freesurfer/tktools/tkregister2.bin
  Reason: image not found

Fix:

You need to install XQuartz. OSX versions 10.6 - 10.9 require XQuartz 2.7.5. OSX versions 10.10 and higher require XQuartz 2.7.6.

https://surfer.nmr.mgh.harvard.edu/fswiki/freesurfer_GUIs_troubleshooting