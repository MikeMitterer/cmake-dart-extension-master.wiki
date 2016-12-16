Welcome to the cmake-dart-extension-master wiki!

Collection of some things I found out while playing with native-extensions for Dart

Your native libraryname should be **\<your extension\>-$ARCH.\<so | dll | dylib\>** then Dart will find
it e.g. on Raspberry AND on Linux

  * More informations [#28138](https://github.com/dart-lang/sdk/issues/28138#issuecomment-267624615)
  * [extensions.cc](https://github.com/dart-lang/sdk/blob/master/runtime/bin/extensions.cc#L30-L38)
