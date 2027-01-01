<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
  <img alt="Hex. Android and cyber security." src="assets/banner-light.png" width="100%">
</picture>

I fix bugs in open-source Android and security projects. Some are already reported and some I find in the code. I test each fix before I send it in.

### Merged work

**[AutoPWN Suite](https://github.com/GamehunterKaan/AutoPWN-Suite)**, a vulnerability scanner

- [#256](https://github.com/GamehunterKaan/AutoPWN-Suite/pull/256): web checks now go to the hostname you asked for
- [#251](https://github.com/GamehunterKaan/AutoPWN-Suite/pull/251): the local network range is now detected on macOS

**[PatchScope](https://github.com/brunnojob/patchscope)**, a security checker for code changes

- [#123](https://github.com/brunnojob/patchscope/pull/123): it now warns when an app is left in debug mode or allows unencrypted connections

### In review

- [Apktool #4293](https://github.com/iBotPeaches/Apktool/pull/4293): the Android app decoder keeps links and number placeholders in plural texts intact
- [Apktool #4283](https://github.com/iBotPeaches/Apktool/pull/4283): the Android app decoder no longer stops on some texts that contain emoji
- [MobSF #2825](https://github.com/MobSF/Mobile-Security-Framework-MobSF/pull/2825): the app scanner recognises many more ad and tracking services by their web address
- [MobSF #2820](https://github.com/MobSF/Mobile-Security-Framework-MobSF/pull/2820): the app scanner checks text inside Android apps even when `aapt2` is missing
- [MVT #1079](https://github.com/mvt-project/mvt/pull/1079): the phone spyware checker keeps checking when a device reports an invalid patch date
- [mitmproxy #8767](https://github.com/mitmproxy/mitmproxy/pull/8767): exporting captured traffic to a web page no longer stops on some flows

### Get in touch

[Open an issue](https://github.com/hexadi-dev/hexadi-dev/issues/new) on this repository. If it's about one of my fixes, include a link to the pull request.
