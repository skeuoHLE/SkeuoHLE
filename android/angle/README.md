# ANGLE

The prebuilt libraries in `android/app/jniLibs/arm64-v8a/`
(`libEGL_angle.so`, `libGLESv1_CM_angle.so`, `libGLESv2_angle.so`,
`libfeature_support_angle.so`) are an Android arm64 build of ANGLE, the
OpenGL ES implementation from the ANGLE Project. The embedded core loads them
at run time and falls back to the device's own OpenGL ES driver.

* Version: ANGLE 2.1.1, git hash `7865acacbf63` (as the libraries report it)
* Source code: <https://chromium.googlesource.com/angle/angle/+/7865acacbf63>
* License: BSD 3-Clause (see `LICENSE`)

Third-party code built into these libraries, at the revisions pinned by
ANGLE's `DEPS` file at that commit:

* jsoncpp 1.9.4, in `libfeature_support_angle.so` - MIT (see `LICENSE.jsoncpp`)
  <https://github.com/open-source-parsers/jsoncpp>
* astc-encoder `2319d9c4d4af53a7fc7c52985e264ce6e8a02a9b`, used for ASTC
  texture decompression in `libGLESv2_angle.so` - Apache 2.0
  (see `LICENSE.astc-encoder`) <https://github.com/ARM-software/astc-encoder>
