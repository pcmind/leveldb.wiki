[![Coverage Status](https://coveralls.io/repos/github/pcmind/leveldb/badge.svg?branch=master)](https://coveralls.io/github/pcmind/leveldb?branch=master) [![Build Status](https://travis-ci.org/pcmind/leveldb.svg?branch=fixoverlapexception)](https://travis-ci.org/pcmind/leveldb) [![Build status](https://ci.appveyor.com/api/projects/status/kkiy4t9983gsy6bj?svg=true)](https://ci.appveyor.com/project/pcmind/leveldb)

# LevelDB port in Java (fork of [dain/leveldb](/dain/leveldb))

This is a fork of [dain/leveldb](/dain/leveldb) maintaining the original project goal: "a feature complete implementation that is within 10% of the performance of the C++ original and produces byte-for-byte exact copies of the C++ code".

## Why fork?
The original [googl/leveldb](/google/leveldb) is fabulous and I want to have a good port of it to Java and be able to use it on any platform(no JNI). I found [/dain/leveldb](/dain/leveldb) had already a lot of work in that direction but was lacking some features and some issues to resolve. It has (almost) no activity and tickets/pull request have no response. I did try to contact original author without success. Bugs and missing features led me to make my own branch. 

It is pretended to create a  Util full feature parity is reach, the code should mostly similar with original, and easily comparable) 

## Objectives
Make a pure Java implementation of Google LevelDB with all its features and details of implementation and file compatibility. 

For parity with Google Leveldb:
* [x] Fix multiple issues found in original fork source 
* [ ] Port all missing unit tests - Ongoing
* [x] Refactor file access to simplify testing and reduce code duplication.
* [x] Manage snapshot by reference counting and not with GC
* [x] Add bloom filters
* [x] Add LRU block cache
* [x] Fix compaction issues
* [x] Add more fine grained locking, improve concurrent read/write 
* [ ] Should run correctly on all platforms: Android, Windows, Linux, Mac, Solaris
* [ ] Improve exception handling - ongoing
* [x] Make file usage management predictable without relying on GC and cleanup thread pool. (This was the cause of many out of memory)
* [x] Make CRC check possible and port fault tests
* [x] Reverse iterator

Diverge in some aspect to improve performance in Java world
* [ ] Enable to usage of other CRC implementation like java.util.zip.CRC32 (much faster on DirectBuffer)

Maintaining performance: Some preference loss is expected over [/dain/leveldb](/dain/leveldb) mostly in single thread, but a good performance boost is visible in multi-thread environment.

