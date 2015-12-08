<small style="text-align:right">https://github.com/wyrdmeister/OnlineAnalysis/wiki[Home]</small>
At the present time, only the Linux platform is supported. The suggested version of Linux, for which detailed instructions are given, is Ubunti (12.04 or later). From the hardware point of view, at least 4Gb of RAM are strongly recommended.

### Download files

... 


### Installation instructions

Follow these instructions if you are using a Linux distribution. The installation procedure has been tested with Ubuntu Linux 12.04 (64-bit version) and is guaranteed to work on this distribution. Using newer version of Ubuntu or other Linux distributions should be fine but differenent versions of the libraries may introduce problems (this is mostly true for old distributions). The commands given below will work on an Ubuntu distribution but the steps are the same for every Linux distribution.

1. You must have Python 2.7 installed. To check run the following command from a terminal:
<pre>python --version</pre>
2. Check if you have the numpy library installed giving this command from a terminal:
<pre>python -c 'import numpy; print numpy.version.version'</pre>
If the module is installed you should see its version number printed (should be 1.6.1 on Ubuntu 12.04). If a ImportError message appears you have to install the numpy library. On an Ubuntu/Debian system open a terminal and run the following command:
<pre>sudo apt-get install python-numpy</pre>
3. Check if you have the h5py library installed giving this command from a terminal:
<pre>python -c 'import h5py; print h5py.version.version'</pre>
If the module is installed you should see its version number printed (should be 2.0.1 on Ubuntu 12.04). If a ImportError message appears you have to install the h5py library. On an Ubuntu/Debian system open a terminal and run the following command:
<pre>sudo apt-get install python-h5py</pre>
4. Check if you have the PyQt4 library installed giving this command from a terminal:
<pre>python -c 'from PyQt4 import QtCore; print QtCore.PYQT_VERSION_STR'</pre>
If the module is installed you should see its version number printed out (should be 4.9.1 on Ubuntu 12.04). If a ImportError message appears you have to install the matplotlib library. On an Ubuntu/Debian system open a terminal and run the following command:
<pre>sudo apt-get install python-qt4</pre>
5. Check if you have the matplotlib library installed giving this command from a terminal:
<pre>python -c 'import matplotlib; print matplotlib.__version__'</pre>
If the module is installed you should see its version number printed out (should be 1.1.1rc on Ubuntu 12.04). If a ImportError message appears you have to install the matplotlib library. On an Ubuntu/Debian system open a terminal and run the following command:
<pre>sudo apt-get install python-matplotlib</pre>
6. Download the OACommon-x.y.z.zip file from the link above and extract all the files into a folder. Then open a terminal and from the directory containing the files run the following command:
<pre>sudo python setup.py install</pre>
7. Download the OAGui-x.y.z.zip file from the link above and extract all the files into a folder. Then open a terminal and from the directory containing the files run the following command:
<pre>sudo python setup.py install</pre>
8. Now you can find the links to run the OA applications in your applications menu.