# plymouth 24.004.60 Ubuntu 0ubuntu8 (henn)

This is the Ubuntu 26.04 plymouth source
(`applied/24.004.60+git20250831.4a3c171d-0ubuntu8` from
https://git.launchpad.net/ubuntu/+source/plymouth, Debian patches applied)
with local patches. Each patch lives on its own `henn/<name>` branch, and
`henn/main` merges all of them on top of that tag.

| Branch | Patch |
|---|---|
| `henn/drm-retain-scanout` | Keep the splash on screen when plymouthd quits with `--retain-splash` |

## henn/drm-retain-scanout

With `plymouth quit --retain-splash`, plymouthd exits without closing the DRM
device. The kernel then removes its framebuffer on fd close, which turns the
display plane off, so the screen blinks black between the splash and the
next thing drawn (fbdev restore or the display manager). The DRM renderer
now drops its framebuffers with `drmModeCloseFB` (Linux 6.8+) when it is
unloaded in that state. CloseFB keeps a framebuffer that is on screen alive,
so the splash stays until something replaces it.

Only the DRM renderer plugin changes, so only `drm.so` is installed over
the packaged one:

```sh
meson setup build --prefix=/usr --libdir=lib/x86_64-linux-gnu \
  -Dgtk=disabled -Ddocs=false -Dpango=disabled -Dfreetype=disabled \
  -Dupstart-monitoring=false -Dtracing=true -Dsystemd-integration=false
meson install -C build --destdir "$PWD/stage" --strip
sudo dpkg-divert --add --rename \
  --divert /usr/lib/x86_64-linux-gnu/plymouth/renderers/drm.so.distrib \
  /usr/lib/x86_64-linux-gnu/plymouth/renderers/drm.so
sudo install -m644 stage/usr/lib/x86_64-linux-gnu/plymouth/renderers/drm.so \
  /usr/lib/x86_64-linux-gnu/plymouth/renderers/drm.so
sudo update-initramfs -u
```

Install from the staging directory with `--strip`: a build-tree binary keeps
a RUNPATH into `build/` and dracut fails to resolve it.

## Rebuilding on a new Ubuntu plymouth

```sh
git fetch https://git.launchpad.net/ubuntu/+source/plymouth --tags
git rebase --onto <new-tag> <old-tag> henn/drm-retain-scanout
git checkout -B henn/main <new-tag>
git merge --no-ff henn/drm-retain-scanout
```

Then add this file back to `henn/main`.
