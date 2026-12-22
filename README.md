# Hackers, six builds in a row

A fork of [weiran/Hackers](https://github.com/weiran/Hackers) with one workflow added, for the [iOS build benchmark](https://github.com/xenobox-dev/ios-build-benchmark).

It answers one question: how long does a build take when the one before it has already run? It builds the last six commits that changed Swift code one after the other, as if they had been pushed one by one. The first build finds nothing. Each later one finds what the service kept of the build before it.

| Build | Commit |
|---|---|
| 1 | [7a2814f02](https://github.com/weiran/Hackers/commit/7a2814f020442a2d96133901e40f83e45d12451e) Mark posts read when opening links |
| 2 | [5abcc3ad3](https://github.com/weiran/Hackers/commit/5abcc3ad3c1b7c11ab47e346140457454296aaa9) Add Safari action to comments share sheet |
| 3 | [fe9e078e0](https://github.com/weiran/Hackers/commit/fe9e078e0866dac87f5909a69aa00a1f600fbb04) Fix title pill hit target |
| 4 | [462772564](https://github.com/weiran/Hackers/commit/4627725643155fcca56b1ba004fd9245999baa39) Clarify title pill hit testing workaround |
| 5 | [bd84a5423](https://github.com/weiran/Hackers/commit/bd84a54239f5664ebfc18a077288eb4dbf36de9d) Fix embedded browser external open |
| 6 | [b60c50c52](https://github.com/weiran/Hackers/commit/b60c50c527fdf38a48b24cfeb56831247b1b2453) Prevent post pill counts from wrapping |

On GitHub a [cache step made for Xcode](https://github.com/irgaly/xcode-cache) keeps the build files between jobs. XenoBox keeps them by itself, so its workflow, xenobox.yml, has the same steps without that one. The commits, the Xcode version (26.6) and the build commands are the same.

The app belongs to its authors. Its code is on the [master](https://github.com/xenobox-dev/benchmark-hackers/tree/master) branch, unchanged.
