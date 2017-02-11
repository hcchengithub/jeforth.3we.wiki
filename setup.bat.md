S e t u p . b a t

jeforth applications often need their own **home directory**. Chrome App and Chrome Extension both require a 'manifest.json' file at their home directory. So the jeforth.3we directory can not be the common home. Other requirements like 3nw's package.json and jeforth.3nw.html; 3nd's jeforth.3nd.js; and 3htm's index.html although they are not conflicting. Each application to have their own directory but share the same GitHub repository through mirror linkages of **symbolic link** and **hard link** is thus the solution for Windows 8 or Windows 10.

This batch program jeforth.3we\batch.bat creates application directories: jeforth.3ca, jeforth.3ce, jeforth.3hta, jeforth.3nw, and jeforth.3nd. They are mirrors of subset of jefforth.3we. It's safe to delete application directories. Run setup.bat again to rebuild them if any of them are not existing. setup.bat won't rebuild existing application if its directory is already existing.

Note! This batch must be "Run as administrator" due to priviledge commands like mklink.exe and fsutil.exe are utilized. Right click setup.bat and select "Run as administrator" to run it.

H.C. Chen 13:24 2016-11-22