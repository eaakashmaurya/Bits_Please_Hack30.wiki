Clone repository:

`git clone https://github.com/davisking/dlib.git`

Dependencies:

```
apt-get install -y --fix-missing \
    build-essential \
    cmake \
    gfortran \
    git \
    wget \
    curl \
    graphicsmagick \
    libgraphicsmagick1-dev \
    libatlas-base-dev \
    libavcodec-dev \
    libavformat-dev \
    libgtk2.0-dev \
    libjpeg-dev \
    liblapack-dev \
    libswscale-dev \
    pkg-config \
    python3-dev \
    python3-numpy \
    software-properties-common \
    zip \
```
Build main dlib library:
```
cd dlib
mkdir build; cd build; cmake ..; cmake --build .
```
Build and Install python extensions
```
cd ..
python3 setup.py install
```
Install module:

`pip install face_recognition`

[For Windows (Unofficial)](https://github.com/ageitgey/face_recognition/issues/175#issue-257710508)

[Webcam Demo](https://github.com/ageitgey/face_recognition/blob/master/examples/facerec_from_webcam_faster.py)

**Note:** Webcam requires `opencv-python` and `PyQt5`. Tested on `PyQt5==5.15.3` with `opencv-python==4.3.0.36`

