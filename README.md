This repository is custom and is intended to fix the compile for Android Lollipop builds up to January 27th 2014.

This is as a result of the commit "Move frameworks/base/tools/ to frameworks/tools/", which moves all tools to the repo. Unfortunately the repo is not accessible in AOSP or was
deleted. This was reverted on January 27th 2014, where the tools were brought back to frameworks/base.

This repo essentially serves as a way to direct the compiler to frameworks/tools.
