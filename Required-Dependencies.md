Whipper relies on the following packages in order to run correctly and provide all the supported features:

- [cdparanoia](https://www.xiph.org/paranoia/), for the actual ripping
- [cdrdao](http://cdrdao.sourceforge.net/), for session, TOC, pre-gap, and ISRC extraction
- [GStreamer](https://gstreamer.freedesktop.org/) and its python bindings, for encoding (it's going to be removed soon™)
  - `gstreamer0.10-base-plugins` (or `gstreamer0.10-plugins-base` depending on Linux distro) >= **0.10.22** for appsink
  - `gstreamer0.10-good-plugins` (or `gstreamer0.10-plugins-good`) for wav encoding (it depends on the Linux distro used)
  - `python-gst0.10` (GStreamer Python bindings)
- [python-musicbrainzngs](https://github.com/alastair/python-musicbrainzngs), for metadata lookup
- [python-setuptools](https://pypi.python.org/pypi/setuptools), for installation, plugins support
- [python-cddb](http://cddb-py.sourceforge.net/), for showing but not using metadata if disc not available in the MusicBrainz DB
- [pycdio](https://pypi.python.org/pypi/pycdio/) (to avoid bugs please use `pycdio` **0.20** & `libcdio` >= **0.90** or, with previous `libcdio` versions, `pycdio` **0.17**), for drive identification
  - Required for drive offset and caching behavior to be stored in the configuration file
- [libsndfile](http://www.mega-nerd.com/libsndfile/), for reading wav files
- [flac](https://xiph.org/flac/), for reading flac files
- [sox](http://sox.sourceforge.net/), for track peak detection
- [python-gobject-2](https://packages.debian.org/en/jessie/python-gobject-2), required by `task.py`

## Getting Dependencies

### Ubuntu

```
# Core components
sudo apt-get install cdparanoia cdrdao flac gstreamer0.10-plugins-base gstreamer0.10-plugins-good libcdio-dev libsndfile1-dev python-cddb python-gst0.10 python-gobject python-musicbrainzngs python-mutagen python-setuptools sox

# Pip components
sudo apt-get install libiso9660-dev python-pip swig
pip install pycdio --user
```

Unfortunately the gst-0.10 libraries are not available on Ubuntu 16.10 However some users have had success downloading the packages from http://packages.ubuntu.com/xenial/allpackages and installing manually.

- `gstreamer0.10-plugins-good_0.10.31-3+nmu4ubuntu2.16.04.2_amd64.deb`
- `gstreamer0.10-plugins-base_0.10.36-2_amd64.deb`
- `libpng12-0_1.2.54-1ubuntu1_amd64.deb`

The plan is to remove this dependency completely.