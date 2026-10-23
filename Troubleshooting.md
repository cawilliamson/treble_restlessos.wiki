## 5G not available

1. Open **Settings > Treble Settings > Misc features** and enable **Force Display 5G network**.
2. Dial `*#*#4636#*#*`, open **Phone information** and set the preferred network type to `NR/LTE/WCDMA` (NR is 5G).
3. Turn mobile data off and on again.

The network settings will keep showing LTE as the preferred network type. Leave it as it is, the value set in step 2 is the one used.

## No push notifications after a restore

After restoring app data or reinstalling Google Play services / microG, apps can keep a stale push registration and stop receiving notifications. Run this in a root shell (`adb root` on a debug build, or `su`) to clear it and force-stop every user app, so they register again on next launch:

```sh
pm list packages -3 | cut -d: -f2 | xargs -n 1 -P$(nproc) sh -c 'rm -f /data/data/$1/shared_prefs/com.google.android.gms.appid.xml && am force-stop $1' _
```

## MediaTek: apps have no internet access

Some MediaTek devices on kernel 4.14 / 4.19 ship a vendor kernel patch that breaks BPF map updates. Android's BPF-based networking, including the firewall and RestlessOS's per-app network permission, stops working: apps have no internet access even though they're allowed, or firewall rules don't apply.

This can't be fixed from the GSI, the bug is in the vendor kernel. Patch the kernel with [mtk-bpf-patcher](https://github.com/R0rt1z2/mtk-bpf-patcher) by R0rt1z2. There is also an [APK version](https://xdaforums.com/attachments/mtk-bpf-patcher-release-apk.6238876/) that patches on-device, untested by us. More details in the [XDA thread](https://xdaforums.com/t/mtk-4-14-kernel-bpf-patching.4717277/) and the [README](https://github.com/cawilliamson/treble_restlessos#mediatek-bpf-bug-kernel-414--419).

Back up your boot image before patching, see [Backing up your device](Backing-up-your-device).
