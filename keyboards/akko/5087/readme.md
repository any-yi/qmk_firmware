# 5087

A customizable 80% keyboard.

* Keyboard Maintainer: [jonylee@hfd](https://github.com/jonylee1986)
* Hardware Supported:Akko 5087
* Hardware Availability: [akko](https://www.akkogear.com/)

Make example for this keyboard (after setting up your build environment):

    make akko/5087:default

Flashing example for this keyboard:

    make akko/5087:default:flash
    
**Reset Key**: Hold down the key located at *K000*, which programmed as *Esc* while plugging in the keyboard.

See the [build environment setup](https://docs.qmk.fm/#/getting_started_build_tools) and the [make instructions](https://docs.qmk.fm/#/getting_started_make_guide) for more information. Brand new to QMK? Start with our [Complete Newbs Guide](https://docs.qmk.fm/#/newbs).

## docker 编译烧写

```shell
git clone --depth 1 --recurse-submodules https://github.com/qmk/qmk_firmware.git
cd qmk_firmware
sudo util/docker_build.sh akko/5087:default
# 通电前长按左上角 Esc 键进入 boot 刷机模式
qmk flash ./akko_5087_default.bin
```
