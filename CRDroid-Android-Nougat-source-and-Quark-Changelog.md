###[This Changelog was generated automatically Click here to see how](https://github.com/bhb27/scripts/blob/master/etc/changelog.sh)

CRDroid Android Nougat source and Quark Changelog:
============================================================

11-14-2016
====================

####Device specific Changes of 11-14-2016 Start:

####Kernel/Quark/
* 3a17348 qcacld-2.0: Remove wlan firmware and driver debug logging as per Moto stock driver Signed-off-by: Felipe Leon <fglfgl27@gmail.com>
* 8805680 wcnss: Avoid user buffer overloading for write cal data compare size of allocated cal data buffer from heap and count bytes provided to write by user to avoid heap overflow for write cal data.
* 831cdc9 wlan: fix buffer overflow in linkspeed ioctl In linkspeed ioctl handler, mac address array is allocated a size of MAC_ADDRESS_STR_LEN, which is 18 bytes taking account of null terminator '\0'. But in code, a null terminator is being manually added at index MAC_ADDRESS_STR_LEN. This would overflow the buffer and hence null terminator should be added at MAC_ADDRESS_STR_LEN -1.
* f46cfeb qcacld-2.0: Resolve buffer overflow issue while processing GET_CFG IOCTL There is a possibility of buffer overflow while processing GET_CFG IOCTL to retrieve ini parameters from a global array, because of invalid if condition. Resolve buffer overflow issue by correcting if condition.
* 61494e4 Defconfig dis Metallica finger print sensor device doesnot have the hard

####Device specific Changes of 11-14-2016 End.

***

####CRDroid Android Nougat source changes of 11-14-2016:

####frameworks/base/
* ea3a60f SettingsProvider: allow ambient display/doze mode to be overlayed

####hardware/qcom/media/
* c69ed02 media: Correct symlink for msm8084

####hardware/qcom/media-caf/apq8084/
* 84d4fa5 mm-video: vidc: Disable test modules
* 1e8cf83 mm-video-v4l2: vidc: fix matching of extension strings
* 1314de6 mm-video: vidc: Advertise the correct max supported level

####packages/apps/Settings/
* 796caff Revert "Add CPU & RAM info."
* 2f98d04 Settings: display: Clean up expanded desktop

####packages/apps/crDroidSettings/
* bb2704f Merge pull request #10 from beroid/7.1
* 54389c3 crDroid: Update RU translations

####vendor/cm/
* ddb0200 Enable Root app only as default
* 71499ff Add Moto MAXX/Turbo Droid Turbo (quark) maintaner
* afd750c crdroid: Correct links to lg g2 and lg g3
* 1ec71b6 crdroid: Add README with links

####CRDroid Android Nougat source changes of 11-14-2016 End.

11-13-2016
====================

####Device specific Changes of 11-13-2016 Start:

####Kernel/Quark/
* d66bcd7 power:qpnp-charger: extended charge time from 30s to 100s when battery status is near to full
* 8991826 mmc: do not build tests
* 970f015 ARM: dts: msm: disable support of 50MHz for i2c for apq8084
* 74b4d25 ARM: dts: msm: Disable U1U2 low power mode on 8084
* 88d81b3 ext4: fix potential use after free in __ext4_journal_stop
* 72b7e90 block: fix use-after-free in sys_ioprio_get()
* 98f27c0 perf: Fix race in swevent hash
* bf51681 cpufreq: stats: Don't update cpufreq_stats_table if it's NULL
* a9d7f65 cpufreq: stats: Print error messages if table initialization fails
* 13d366e timer: make deferrable cpu unbound timers really not bound to a cpu
* 363885e proc: stat: fix idle time jump
* 4c527fe Revert "Revert "nohz: Fix idle ticks in cpu summary line of /proc/stat""
* 9504b7c tick: don't update idle time if cpu offline
* 3b8935e ipv6: addrconf: validate new MTU before applying it
* 57d0ec3 net: tcp: Scale the TCP backlog queue to absorb packet bursts
* e0e797b ipv4: Don't do expensive useless work during inetdev destroy.
* 4cee4eb msm: perf: fix potential memory errors
* f6bf7ff sdcardfs: Added top to sdcardfs_inode_info
* f9c482c sdcardfs: Fix locking
* a43aadf sdcardfs: Check for other cases on path lookup
* e39a718 sdcardfs: override umask on mkdir and create
* 78d8f1d sdcardfs: fix external storage exporting incorrect uid
* 815973e sdcardfs: Flag files as non-mappable
* b9b2020 sdcardfs: Remove stale dentries when reusing an inode.
* e76b52e mm-video: venc: Correct a typo in variable name depeds on below fix in media https://github.com/bhb27/android_hardware_qcom_media/commit/d2c1e24b65f0b53e4714d1ff7c3a6c692fcbe6d5

####Device specific Changes of 11-13-2016 End.

***

####CRDroid Android Nougat source changes of 11-13-2016:

####build/
* 092821f Merge branch 'cm-14.1' of https://github.com/CyanogenMod/android_build into 7.1
* c84c6b6 core: Remove more color leftovers
* 7a6a13b core: Remove color leftover

####frameworks/base/
* 82e50da Merge branch 'cm-14.1' of https://github.com/CyanogenMod/android_frameworks_base into 7.1
* b897f65 base: Add permissions for default apps
* 72d4dcf Add back button to navbar tuner
* 2afe0b5 base: Switch PolicyControl to WindowManagerPolicyControl
* 291ea44 Add transparency porn [1/2]

####frameworks/opt/net/wifi/
* a5190f3 WifiQualifiedNetworkSelector: turn down the logspam

####hardware/qcom/display-caf/apq8084/
* 5b0eb0f gralloc: Handle RAW_OPAQUE formats similar to blob
* ab928d0 hwc: Start with ROI set to destination
* 73b7937 qservice: Allow camera server to call into HWC
* 558151a Fix duplicate copy file rules
* bed7f10 Merge branch 'caf/LA.BF.2.1.2_rb1.16' of https://github.com/codeaurora-unoffical/platform-hardware-qcom-display into cm-14.1-caf-8084
* eca54e1 Revert "hwc: Fix compile errors after display-frameworks removal"
* 49d11fd Revert "gralloc: Add a switch to use 16 byte pixel alignment"

####hardware/qcom/media-caf/apq8084/
* 58277d2  mm-video: venc: Correct a typo in variable name
* e0fb3f3 mm-video-v4l2: vdec: allocate secure buffer as native_handle
* 73411b9 omx_venc: Handle output buffer parameter in secure mode
* 6d25db7 libstagefrighthw: Remove padding in encoder_nativehandle_buffer_type
* 350a283 mm-video-v4l2: venc: update metadata-type used for HAL1 based recording
* 42accbd DO NOT MERGE mm-video-v4l2: venc: add checks before  accessing heap pointers
* 8c08710 DO NOT MERGE Fix wrong nAllocLen
* 0255938 mm-video-v4l2: venc: Avoid processing ETBs/FTBs in invalid states
* 24beae3 mm-video-v4l2: vdec: Avoid processing ETBs/FTBs in invalid states
* c3c6951 Merge branch 'caf/LA.BF.2.1.2_rb1.16' of https://github.com/codeaurora-unoffical/platform-hardware-qcom-media into cm-14.1-caf-8084

####packages/apps/CMParts/
* cfc95d3 Revert "CMParts: applications: Add Expanded Desktop settings"

####packages/apps/Messaging/
* 03b3372 Replace orange with pixel blue

####packages/apps/Settings/
* da8ebb1 Fix advanced reboot default value
* af4ff89 Update switchbar for expanded desktop

####packages/apps/crDroidSettings/
* a4a1eac Bring back expanded desktop settings
* ffe7e65 Add transparency porn [2/2]

####system/core/
* f422f00 init: Fix possible open file pointer

####vendor/cm/
* 234ba86 Merge branch 'cm-14.1' of https://github.com/CyanogenMod/android_vendor_cm into 7.1
* 3681177 qcom_target: Restore original AOSP hardware/qcom/media pathmap
* aa92150 config: Add missing \ in bootanimation pick
* 7cadb46 overlay: Reduce brightness level while doze
* cc63849 overlay: Update default wallpaper
* afa401d crdroid v1.2
* a44d74e Doze: add doze overlays

####CRDroid Android Nougat source changes of 11-13-2016 End.

11-12-2016
====================

####Device specific Changes of 11-12-2016 Start:

####Device/Quark/
* 5b00074 Quark: Add more mem to dalvik.vm and fix rcs_config path
* b11839c Quark: Volte remove untested services for now
* 4884fd1 Quark: add loging to .sh to make shore they are running just in case things stop running I can check via logcat I Can check via dmesg but I wanna the .sh to tell me it run Change-Id: I530d4c099d10c74a311ee58b422e20e5a5b0146f Signed-off-by: Felipe Leon <fglfgl27@gmail.com>
* 356bc8a Quark: correct start of volte services and improve init.sh
* 60d018c Merge branch 'CR-N' of git+ssh://github.com/bhb27/device_motorola_quark into CR-N_volte2
* 1484287 Quark: update init rom
* 27f1dea Quark: init add radio and cid for xt1225 and xt1250 this prevents wrong setting, some devices don't have sku set
* fa8da8c Quark: patch some SU deniel

####Vendor/Quark/
* a4d2e69 Quark: update iSu latest v 1.5 with selinux patch
* 0c65ee7 Quark: move supolicy to etc/sp rename it to prevent security fails set 444 in device tree to make shore is all "hide"

####Device specific Changes of 11-12-2016 End.

***

####CRDroid Android Nougat source changes of 11-12-2016:

####external/fsck_msdos/
* 674d58f fsck_msdos: Don't use Snapdragon LLVM

####frameworks/base/
* a09664b Rename the backup file to base file when backup exists.
* 0c89b1c Check if anyone could possibly provide service.
* 6674c43 fixed applyConfigurationToResourcesLocked WeakReference is null
* a5c1ca1 Fix static analyzer warnings.
* 34e5aae fixed the watchdog due to the dead lock
* 8a059b0 Handle onOptionsItemSelected for TunerActivity
* da1e768 base: Clean up systemUI tuner
* c24a463 Fix NPE with action bar

####frameworks/native/
* f404a5d binder: protected against null Parcelable
* e608ee6 Rely on the platform -std default.
* 6049712 Remove unused include.
* 8019c2d binder: use sysconf(_SC_PAGESIZE) to get pagesize
* 5de9ee3 Split increments to silence a compiler warning.
* 06d7df7 Switch GLES wrappers over to using Clang (and fix inline assembly).
* a9f989d Atrace: Fix Buffer Overflow when checking kernel function
* 805616a Input: improve touch response slightly

####hardware/qcom/media/
* 88d7385 media: Undo damage to pathmapping
* 3f66f09 mm-video: vidc: Remove hardcoding of BufCountActual
* 2a513bd mm-video: venc: update color format in port-def
* 29d5565 mm-video: venc: Use correct flag for buffer index selection
* bd9d609 mm-video: venc: update allocation-size check for meta-buffer

####packages/apps/OmniSwitch/
* 739dcd3 OmniSwitch: launcher: change from translucent to transparent bars
* b7266f5 OmniSwitch: use gradient backgrounds
* 6489f0d OmniSwitch: time for a fresh look

####packages/services/Telecomm/
* 1d532d3 Telecomm: Forward port phone_type switch support

####system/core/
* 422f671 healthd: dock battery
* deda0d8 healthd: Detect power supply type for all charger devices
* dde613d Revert "healthd: dock battery"

####vendor/cm/
* 660c16e Revert "crdroid: Add back CM setup wizard"
* 410f5ce crdroid: Bring in google assistant
* 09c6a3f crdroid: Add back CM setup wizard

####CRDroid Android Nougat source changes of 11-12-2016 End.

11-11-2016
====================

####Device specific Changes of 11-11-2016 Start:

####Kernel/Quark/
* b3cb31a defconfig  v 1.3

####Device specific Changes of 11-11-2016 End.

***

####CRDroid Android Nougat source changes of 11-11-2016:

####frameworks/av/
* c1382b7 OMXNodeInstance: Fix legacy HAL1 after merge of android-7.1.0_r7

####frameworks/base/
* 50bee6f Pie Tile
* 2cb8376 SystemUI: Add heads up tile
* 035603c Refresh USB tile
* 38579d5 pm: do not verify system apps signatures
* 18d96c9 Checking null in NsdService
* 188b750 Fix race condition when writing UidState of appops.
* 2bac08b Fix NPE from AppOpsManager.checkPackage.
* ea61b57 InputWrapper: opt out early if session == null
* 0318a93 base: no telephony check for airplane mode in globalactions
* f1779be fix foreground process will be mistakenly killed when it uses content provider.
* 4cc95c3 PDBS: bail out early if package name is not defined
* c2ff4aa SystemUI: Don't disable rotation tile
* 6e50f5a Optional screenshot type [1/2]
* 65a4ae6 Merge branch 'cm-14.1' of https://github.com/CyanogenMod/android_frameworks_base into 7.1
* 4d88c39 Revert "Optional screenshot type [1/2]"
* af6624c Revert "Repurpose SystemUI tuner for crDroid Settings"

####packages/apps/CMParts/
* bc5dccc cmparts: Rename reboot to restart in Power menu

####packages/apps/Camera2/
* 35a25ff camera2: Fix NPE

####packages/apps/Settings/
* 17fe356 Revert "Settings: notifications: add tuner's importance level shortcut"
* 5f69075 location: Enable 3dot menu
* 9189768 Open app when clicking on icon in App Info screen
* 4ef9c0b Fix memory leak in Bluetooth settings
* d4fedbb Settings: Fix cannot search paired BT device issue.
* 8684058 Fix crash when rotating HighPowerDetail dialog
* 2cce4d0 Fix NPE when rotating "Saved networks" screen
* caa12d5 Fix NPE in SettingsPreferenceFragment
* f7ae705 Fix InstantiationException when rotating Notification access settings
* 95df1f3 Merge branch 'cm-14.1' of https://github.com/CyanogenMod/android_packages_apps_Settings into 7.1

####packages/apps/crDroidSettings/
* 58fac0b crdroid: Fix power notifications intent

####vendor/cm/
* 5b90ded Merge branch 'cm-14.1' of https://github.com/CyanogenMod/android_vendor_cm into 7.1

####CRDroid Android Nougat source changes of 11-11-2016 End.

11-10-2016
====================

####Device specific Changes of 11-10-2016 Start:

####Device/Quark/
* 7038219 Quark: init use ro.boot.radio and cid to prevent vzw users to run as GSM need to check radio and cid of xt1250 to really improve this
* 8f6b6f7 Quark: enable Snapdragon LLVM Compiler Depends os qcom toolchain not included in repo, did not see improves on the short run Will take over 60% more time to build Maybe it does not pay to use
* 0bf5be9 Quark: add missing cnd service

####Kernel/Quark/
* b1c440c makefile add kernel opt and cache for when building withowt a source
* 081eda5 ASoC: check for null function pointer for dummy device read/write
* 7ac2426 msm: camera: Restructure data handling to be more robust
* f46bd24 msm: sensor: Avoid potential stack overflow
* 10f5fbb qcedev: Validate Source and Destination addresses
* 8209354 ASoC: msm: initialize the params array before using it
* 7381434 arm/configs: quark: disable extra SCSI configs
* 7d3b4b6 soc: qcom: smp2p: Fix kernel address leak
* b307a28 ion: Disable ION_HEAP_TYPE_SYSTEM_CONTIG
* c3b9c6f ASoC: msm: Add Buffer overflow check
* 4a6083f Revert "ASoC: msm: Add Buffer overflow check"
* 8fff624 msm: thermal: Check temperature only if probed
* 106940a  msm: thermal: Add RT priority to kernel hotplug thread
* 6f3043f  msm: thermal: Decouple Gfx phase control monitoring

####Vendor/Quark/
* 37545ad Quark: update blobs from latest shamu + Using latest mpdecision from shamu for test quark 6.0.1 seems to be a little off revert thermal-engine to 6.0.1 for know 7.0 from shamu works just fine testing if the old is better

####Device specific Changes of 11-10-2016 End.

***

####CRDroid Android Nougat source changes of 11-10-2016:

####device/qcom/common/
* a0f2b05 power: msm8937: Improve boost values
* c404f2a power: msm8937: Remove display_hint_sent usage
* 3c49a11 power: msm8937: Fix build warnings

####device/qcom/sepolicy/
* 9e0da1f msm8974: add common sepolicy needed for M blobs on N

####frameworks/av/
* 4435e87 Allow to use baseline profile for AVC recording

####frameworks/base/
* d1a048a Tuner: allow power notif controls to be launched externally
* 34df621 Tuner: hide settings item in dashboard
* 8ed86f5 PowerManager: don't pass NULL pointers to power HAL (2)
* 16eb672 systemui: Fix NPE when changing importance
* 71887d9 Turn on Power Notification Controls by default (1/2)
* 6650cad SystemUI: add more buttons to NavBar Tuner
* 728b07a GlobalActions: Long press screenshot action to take a partial screenshot
* 6a95e12 zygote: Allow device to append extra whitelisted paths
* a0d98fe Merge branch 'cm-14.1' of https://github.com/CyanogenMod/android_frameworks_base into 7.1
* d49eca6 Revert "libhwui: use real-time scheduling"

####packages/apps/Settings/
* 0aaa8d2 Settings: notifications: add tuner's importance level shortcut
* 573414d Turn on Power Notification Controls by default (2/2)
* bf4e859 settings: nfc: Forward port Android Pay removal
* bdadc1e settings: Rename reboot to restart in Power menu

####vendor/cm/
* 9689bb9 build: kernel: Set prefix based on KERNEL_ARCH
* e7573da build: qcom_target: Enable BOARD_USES_ADRENO

####CRDroid Android Nougat source changes of 11-10-2016 End.

11-09-2016
====================

####Device specific Changes of 11-09-2016 Start:

####Device/Quark/
* 060433b Revert "Quark: mkbootimg, compress recovery and boot ramdisks with lzma" After [ quark: use xhdpi resources for recovery ](https://github.com/bhb27/device_motorola_quark/commit/2838c7ed3f013bf6f3cdc5d56ac82decbf208472) recovery is under max size and disabling LZMA can bring small improve in the first boot This reverts commit 3f6ad93045b3e8ba8b40730edfaf59ce8b0d5ec4.
* 9f4dce3 Quark: disable flac offload
* bd1ca5a Quark: reset audio_policy.conf
* 07b1990 Quark: enable ril caf and VERSION_11
* 2838c7e quark: use xhdpi resources for recovery less size for recovery
* cf1a49e Quark: init.sh move to use only one For some reason it start fine on boot but after no
* 28443e9 Quark: volte fix init.rc add a pre selinux for services

####Kernel/Quark/
* f5ef56f defconfig linux 3.10.104
* 23768c4  block: disable entropy contributions for nonrot devices
* 6d848b3 block: disable add_random collecting entropy from a fast drive (SSD or eMMC) slows down.
* 274dc55 defconfig v1.2
* 27f5174 USB: Skip PM_suspend if interface usage count is greater than 0
* 9f2f235 msm: vidc: Convert realloc to resource managed malloc to avoid memleak.
* 528e679 proc: much faster /proc/vmstat
* 9583011 pinctrl: msm: prevent bogus wake up from suspend
* 46abb18 pinctrl: msm: fix potential NULL pointer dereference
* 97a1b6c pinctrl: fix a memleak when freeing maps
* 9e4f756 SUSPEND.c dramatisticaly reduce log spam
* 0429c62 lmk: disable log spam
* 293b711 writeback: fix writeback cache thrashing
* be2ffd8 writeback: fix race that cause writeback hung
* d4fb843 sync: don't block the flusher thread waiting on IO
* c7d1c23 msm: vidc: avoid crash due to division by zero
* 49b9e0d Optimize copy_page for modern ARM platforms
* 3258561 usb: gadget: dwc3: Improve interrupt handler performance
* 0b9c2bb block_dev: implement readpages() to optimize sequential read
* ddd7312 sched: LOAD_FREQ (4*HZ+61) avoids loadavg Moire.
* a8a9442 int_sqrt: Improve 3x faster integer sqrt.
* 801a2b2 int_sqrt.c: Correction square root algo with naming
* 9c9aaa9 Speed up console framebuffer imageblit function Especially on platforms with a slower CPU but a relatively high framebuffer fill bandwidth, like current ARM devices, the existing console monochrome imageblit function used to draw console text is suboptimal for common pixel depths such as 16bpp and 32bpp. The existing code is quite general and can deal with several pixel depths. By creating special case functions for 16bpp and 32bpp, by far the most common pixel formats used on modern systems, a significant speed-up is attained which can be readily felt on ARM-based devices like the Raspberry Pi and the Allwinner platform, but should help any platform using the fb layer.
* 4141037 Optimize kernel cfbfillrect function This is a  patch to speed up the kernel cfbfillrect function used for clearing the screen or filling an area with a solid color.
* 4ddf43e arch: arm: msm-pm: fix pc_debug_counter debugfs entry
* beec2a3 xpad: latest upstream version
* 85caea9 msm: mdss: Fix to validate data copied from user space
* 97dea65 BACKPORT: ALSA: usb-audio: Fix double-free in error paths after snd_usb_add_audio_stream() call
* 99431de BACKPORT: ALSA: usb-audio: Minor code cleanup in create_fixed_stream_quirk()
* 8d38293 kernel/fork: fix CLONE_CHILD_CLEARTID regression in nscd
* 21c708b msm: camera: Fix memory read by adding bounds check
* 65e34cb  APQ8084: 2457600 Is Not A Real Frequency. Replace It With 2419200
* bed5fbd defconfig dis THERMAL_MONITOR
* cdf8633 fs/sysfs/DIR.C remove awfull logspam when using diferent cpu governor
* dadfccd defconf ena CONFIG_INTELLI_THERMAL
* 9ec5a61 Thermal: Change Msm thermal use intellithermal Experimental will try run binary thermal drive with this givin the user the choiceof with will be on
* 706419e Update interactive fix miss merge of impulse add missing function parameters for chill
* bd22d03 include/linux/lcd_notify.h need by zz_movee
* 3366eef cpufreq: Introduce new relation for freq selection Introduce CPUFREQ_RELATION_C for frequency selection. It selects the frequency with the minimum euclidean distance to target. In case of equal distance between 2 frequencies, it will select the greater frequency.
* 837b01e cpufreq: Break out early when frequency equals target_freq
* 9edef0f cpufreq: impulse: Add gfx boost mode
* e0b5fd1 defconfig remove duplo entry
* 9e2d3a1 Fix: drivers/usb/gadget/Kconfig:881:warning: defaults for choice values not supported
* 96793c8 defconfig ena some govs
* bf87155 cpufreq add lock_policy_rwsem function need by some govs
* 83a71ba  cpu: send KOBJ_ONLINE event when enabling cpus
* ba408ab  cpufreq: Clean up after a failing light-weight initialization
* 781ea31  cpufreq: don't send frozen uevent
* 2091ad5  cpufreq: fix uevent broken issue
* 217f0a7 Revert "cpufreq: Don't create empty /sys/devices/system/cpu/cpufreq directory"
* 434acc2 tracepoints: Do not trace when cpu is offline
* d3ac70a3 Add some governors
* 27c4e4f Defconf rename the kernel
* 9de4b12 cpufreq: cpu-boost: Use one work to remove input boost for all CPUs
* 88b4a89 cpufreq: cpu-boost: Support separate input_boost_freq for different CPUs
* 10a02c1 defconfig ena CONFIG_IOSCHED_MAPLE
* e439004 display: add a simple api to query the display state (on/off) at any point in time
* 62de3c1 blk: add maple IO
* 06c175e Defconfig ena all TCP cong
* df830ab defconfig give the kernel a name
* ad46de7 msm: kgsl: Take the pagetable reference count only when needed
* 5211376 Fix  cpufreq: add CPU_FREQ_GOV_KRAKEN
* d5d8a82 msm: kgsl: Report correct GPU frequency in sysfs
* dcbdac1 cpufreq: governor: remove copy_prev_load from 'struct cpu_dbs_common_info'
* e04d64e cpufreq: Fix timer/workqueue corruption by protecting reading governor_enabled
* a9bd034 cpufreq: governor: Be friendly towards latency-sensitive bursty workloads
* 275c804 cpu_freq correct function cpufreq_notify_utilization
* 3af075d scripts/sortextable.h init int relocs_size
* 279825c ARM: 8328/1: remove empty preprocessor #else branch
* b2a0896 ARM: 8171/1: Use current_stack_pointer for return_address
* fb9a6bb ARM: 8160/1: drop warning about return_address not using unwind tables
* 4566212 ARM: 8158/1: LLVMLinux: use static inline in ARM ftrace.h
* 92ad318 Fix cpufreq.c warning: 'show_cpu_utilization'
* a97cedf Fix hotplug/Kconfig endif
* 40fc7e2 defconfig ena state notifier blueplug hotplug andkraken cpugov
* 98581a2 shamu: Add state notifier driver
* c9a0047 Add blu_plug hotplug
* 71ddc48 cpufreq: add CPU_FREQ_GOV_KRAKEN
* 4641a50 Sysfs interface to Enable/Disable CRC Signed-off-by: placiano <placiano80@gmail.com> Signed-off-by: Pafcholini <nadyaivanova14@gmail.com>
* dd4385b Added fsync on/off support: Signed-off-by: Francisco Franco <franciscofranco.1990@gmail.com>
* 0878e13 fs: Async I/O latency to a ssd greatly increased testing https://github.com/googyanas/Googy-Max3-Kernel-for-CM/commit/73b2ce96b1e4ab316d727e7bc62a018e213e3642
* 64d6041 defconfig don't ena CONFIG_PM_SYNC_BEFORE_SUSPEND
* f727652 sched: Fix race in idle_balance()
* 53d7bfa sched: fair The default scheduler policy is 'powersaving' now
* 9cf4171  sched: add sysfs interface for sched_balance_policy selection
* bfc2491 defconfig ena CONFIG_ADRENO_IDLER
* 3433797 msm: kgsl: set the correct max_state
* d795201 PM / devfreq: Get priv data for msm-adreno-tz governor from dev_profile
* 06e5e5c PM / devfreq: Return error when tz init fails
* 2f3a26a devfreq: Introduce Adreno idler for devfreq-based devices Adreno idler by arter97 - Idling algorithm, an efficient workaround for msm-adreno-tz's overheads.
* 75da225 defconfig ena CONFIG_SUSPEND_TIME_TIMEKEEPING
* ff7b024 power: Avoids bogus error messages for the suspend aborts.
* da7ba956a PM / Sleep: Print last wakeup source on failed wakeup_count write
* 96c5c44 pm: suspend: read suspend time from timekeeping
* 7342e62 power: make sync on suspend optional
* 2c98654 Defconfig ena CONFIG_MSM_CPU_VOLTAGE_CONTROL
* 247f5a5 Quark: user voltage control Signed-off-by: flar2 <asegaert@gmail.com> Signed-off-by: Brandon Berhent <bbedward@gmail.com>
* 61c5790 msm: mdss: Fix include path for more environments Spell out the path to the tracer include file so that it works in all build environments.
* 5e2ad3d msm: mdss: Add KCAL support for post processing control [v2] Included last Commits on Aug 29, 2015
* 5eff38c power: bcl: Fix BCL code for enabling the monitoring by default
* 41259ce power: battery_current_limit: Ensure 1 sec delay before queuing work
* cdb3433 power: battery_current_limit: Remove hotplug control completely
* e9ac9d8 net: diag: Add the ability to destroy a socket.
* 10ad5b1 UPSTREAM: selinux: fix bug in conditional rules handling
* c2f6d2b selinux: nlmsgtab: add SOCK_DESTROY to the netlink mapping tables
* 48ade55 selinux: do not check open perm on ftruncate call
* 91a8fe2 selinux: Android kernel compatibility with M userspace
* f6706de selinux: extended permissions for ioctls
* 5d00683 security: add ioctl specific auditing to lsm_audit
* eddd5df selinux: remove unnecessary pointer reassignment
* ade6ecb Revert "security: lsm_audit: add ioctl specific auditing"
* 36d76a9 Revert "SELinux: per-command whitelisting of ioctls"
* ddb579c Revert "SELinux: use deletion-safe iterator to free list"
* bc89128 Revert "SELinux: ss: Fix policy write for ioctl operations"
* 991049a fs: Add TTY PM IOCTLs to compat table Augment the compat ioctl table with entries for PM control of TTY devices. These compat entries were not present since other TTY/serial core drivers were not using them.
* 9f20b4d Partial Revert "sdcardfs: Update API to prevent errors" Only need this if update fs to 3.18 4.5 This reverts commit 8b8732749ce1c00dba1ae43dcd22f4b59e4a9d29.
* b5999e0 defconfig dis ESD_FS ena SDCARD_FS
* 94a58f9 sdcardfs: fix itnull.cocci warnings
* b0d98f3 sdcardfs: Truncate packages_gid.list on overflow
* 63d5155 sdcardfs: Update API to prevent errors
* 2932964 fuse: Add support for d_canonical_path
* 1d66591 vfs: change d_canonical_path to take two paths
* c8017bd5 sdcardfs: remove unneeded __init and __exit
* 38a0e42 sdcardfs: Remove unused code
* e0f7a35 sdcardfs: remove effectless config option
* 68b420d inotify: Fix erroneous update of bit count
* b9ab378 sdcardfs: Add support for d_canonicalize
* 34c5c2f vfs: add d_canonical_path for stacked filesystem support
* 80ed1b9 sdcardfs: Bring up to date with Android M permissions:
* 05b1856 sdcardfs: Changed type-cast in packagelist management
* fef9f2e sdcardfs: port to 3.10
* e19c83a Initial port of sdcardfs
* d4bd58d Linux 3.10.104
* 84956df mm: remove gup_flags FOLL_WRITE games from __get_user_pages()
* 826aea7 xen-netback: ref count shared rings
* fccfc36 security: let security modules use PTRACE_MODE_* with bitmasks
* d9b9864 MIPS: KVM: Check for pfn noslot case
* 061ab9c mm: thp: fix SMP race condition between THP page fault and MADV_DONTNEED
* f621c1a ACPI / sysfs: fix error code in get_status()
* 9b3dc5b staging: comedi: daqboard2000: bug fix board type matching code
* ac79b04 crypto: nx - off by one bug in nx_of_update_msc()
* 265e0a8 megaraid_sas: Fix probing cards without io port
* 7933d33 aacraid: Check size values after double-fetch from user
* 3a6854a PCI: Limit config space size for Netronome NFP4000
* 24749cb PCI: Add Netronome NFP4000 PF device ID
* 9247a35 PCI: Limit config space size for Netronome NFP6000 family
* af451e7 PCI: Add Netronome vendor and device IDs
* e537931 PCI: Support PCIe devices with short cfg_size
* 05acc48 Revert "powerpc/tm: Always reclaim in start_thread() for exec() class syscalls"
* 5c8163e KEYS: Fix short sprintf buffer in /proc/keys show function
* ee6507a Silence all the things
* 5373ed6 defconfig ena CONFIG_SOUND_CONTROL_HAX_3_GPL
* 89befd2 Sound Control: initial bring up for Nexus 6 Linux 3.10 kernel driver Initial import of FauxSound Driver 3.6 from 3.4 linux kernel drivers tailored for Nexus 6

####Vendor/Quark/
* a395254 Quark: update my apps

####Device specific Changes of 11-09-2016 End.

***

####CRDroid Android Nougat source changes of 11-09-2016:

####android/
* 1a4a947 Merge branch 'cm-14.1' of https://github.com/CyanogenMod/android into 7.1
* 4f70e6e cm: android-7.1.0_r7

####build/
* 5335090 Merge branch 'cm-14.1' of https://github.com/CyanogenMod/android_build into 7.1
* c2de06e Merge tag 'android-7.1.0_r7' of https://android.googlesource.com/platform/build into HEAD

####device/qcom/common/
* 3d9d25c qc: Add guard makefile for binaries repo

####external/bash/
* 3088421 Revert "bash: prefer toybox's ls"

####frameworks/av/
* 721cd20 libstagefright: fix camera/encoder for targets that using native handle source
* c3c767d Merge tag 'android-7.1.0_r7' of https://android.googlesource.com/platform/frameworks/av into HEAD

####frameworks/base/
* 3a597b4 base: Rename reboot to restart in Power menu
* 998fbb3 Merge branch 'cm-14.1' of https://github.com/CyanogenMod/android_frameworks_base into 7.1
* 37402e3 batteryservice: Remove remnants of CAF's HVDCP changes
* 182f38e Add CMSDK resource APK to Zygote FD whitelist
* 527bbc0 Merge tag 'android-7.1.0_r7' of https://android.googlesource.com/platform/frameworks/base into HEAD

####frameworks/opt/telephony/
* c5c2808 Merge tag 'android-7.1.0_r7' of https://android.googlesource.com/platform/frameworks/opt/telephony into HEAD

####hardware/qcom/audio/default/
* f864766 post_proc: use pathmap for include path
* 930f147 Merge tag 'android-7.1.0_r7' of https://android.googlesource.com/platform/hardware/qcom/audio into HEAD

####packages/apps/Bluetooth/
* 699645f Merge tag 'android-7.1.0_r7' of https://android.googlesource.com/platform/packages/apps/Bluetooth into HEAD

####packages/apps/CMParts/
* cdc66f0 CMParts: rotation: Clean up UI and code

####packages/apps/Dialer/
* 04b5435 Merge branch 'cm-14.1' of https://github.com/CyanogenMod/android_packages_apps_Dialer into 7.1

####packages/apps/Launcher3/
* dc60131 Merge branch 'cm-14.1' of https://github.com/CyanogenMod/android_packages_apps_Launcher3 into 7.1
* 53eefc5 Merge tag 'android-7.1.0_r7' of https://android.googlesource.com/platform/packages/apps/Launcher3 into HEAD

####packages/apps/Settings/
* 888aed4 Merge branch 'cm-14.1' of https://github.com/CyanogenMod/android_packages_apps_Settings into 7.1
* 6c57ef8 Merge tag 'android-7.1.0_r7' of https://android.googlesource.com/platform/packages/apps/Settings into HEAD

####packages/providers/DownloadProvider/
* 9bfe375 Merge tag 'android-7.1.0_r7' of https://android.googlesource.com/platform/packages/providers/DownloadProvider into HEAD

####packages/services/Telephony/
* 47c8904 Merge branch 'cm-14.1' of https://github.com/CyanogenMod/android_packages_services_Telephony into 7.1
* c13a547 Merge tag 'android-7.1.0_r7' of https://android.googlesource.com/platform/packages/services/Telephony into HEAD

####system/core/
* 8f0937d Merge tag 'android-7.1.0_r7' of https://android.googlesource.com/platform/system/core into HEAD

####system/media/
* adae89b Merge tag 'android-7.1.0_r7' of https://android.googlesource.com/platform/system/media into HEAD

####system/sepolicy/
* d986f3e Merge branch 'cm-14.1' of https://github.com/CyanogenMod/android_system_sepolicy into 7.1
* da1033f Merge tag 'android-7.1.0_r7' of https://android.googlesource.com/platform/system/sepolicy into HEAD

####vendor/cm/
* 9e2f424 Merge branch 'cm-14.1' of https://github.com/CyanogenMod/android_vendor_cm into 7.1

####CRDroid Android Nougat source changes of 11-09-2016 End.

11-08-2016
====================

####Device specific Changes of 11-08-2016 Start:

####Device/Quark/
* 6e2f8dc Quark: remove init.clean run all in the post_init
* 4b45e48 Quark: Update init clean add new vzw blob and up init volte
* b94e7bb Merge branch 'CR-N' of git+ssh://github.com/bhb27/device_motorola_quark into CR-N_volte2
* 22d05a3 Quark: add init volte files

####Device specific Changes of 11-08-2016 End.

***

####CRDroid Android Nougat source changes of 11-08-2016:

####bootable/recovery/
* de8de5f Constrain log text output to bottom quarter of the screen.
* 55ade75 Remove duplicate draw_background_locked() call.

####build/
* a0ae508 build: Require devices to opt-in for SDCLANG

####frameworks/base/
* 14d1cfd PackageInstallerSession: use ftruncate if fallocate is ENOTSUP

####packages/services/Telecomm/
* e496041 Ignore null groupId when restoring default account.

####vendor/cm/
* c86fb12 cm: Fix bootanimation sorting
* 4f17434 common: add quotes to satisfy kati/bash/make/whatever

####vendor/cmsdk/
* 7f19e74 PerformanceManager: Fix power hint values

####CRDroid Android Nougat source changes of 11-08-2016 End.

11-07-2016
====================

####Device specific Changes of 11-07-2016 Start:

####Device/Quark/
* 2ec6404 Quark: Fix start of my .sh Don't know way on boot works on boot complet no selinux is a mess on 7
* a217b59 Quark: boardconfig remove camera flag no need anymore

####Device specific Changes of 11-07-2016 End.

***

####CRDroid Android Nougat source changes of 11-07-2016:

####frameworks/av/
* fdde5b2 Camera: Support obtaining camera memory from MemoryHeapIon
* 0e9394b Merge branch 'av-aosp.lnx.2.0.r5-rel' of git://codeaurora.org/platform/frameworks/av into cm-14.1

####frameworks/base/
* f17619e connectivity: Configure additional TCP parameters
* 778f5f2 Fix nav bar showing always on the left when rotated to 270 degrees.
* e3fe757 pm: Fix NPE
* 52ef85a SystemServer: Do not start Atlas Service on lowram devices.
* b082881 Fix long press volume buttons skip tracks

####frameworks/native/
* d7b29fa binder: Squashed commit of MemoryHeapBaseIon

####frameworks/opt/setupwizard/
* b9dc8b2 Fix setupwizard crashes for tablets

####frameworks/opt/telephony/
* ec18aba Add dummy SUB record in CDMA NV mode
* 6b3b5b8 Send EVENT_NV_READY to GsmCdmaPhone
* 1bcf4b7 tests: Update SubscriptionInfo parameters to match fwb
* 7893415 Telephony: fix SMS NPE
* aa9bab9 Phone App crash: process com.android.phone has stopped.
* 6e91f68 Single digit MMI codes cause CTS to fail
* 9766216 GsmMmiCode: Fix USSD NPE
* 2a16b66 For NV-based devices like CDMA only devices, ignore ICC Card status change EVENT.
* 213e3cd Suppress error pop-ups for single digit dials.
* 3eae650 MMS: Update apnProfileID for MMS only apn.
* a357ec0 telephony: Configure additional TCP parameters
* 3800210 telephony: Fix NPE when switching data SIM

####hardware/ril-caf/
* 03a5a1d Properly parcel v6 RIL_CellInfo GSM cell response.

####packages/apps/Dialer/
* 1e5c3de Re-add call recording feature.
* c4ac6d5 Revert "nCallUI: Add support for call recording"
* 425abd4 InCallUI: Fix background colour of tabs on DSDA phones
* c1e1098 Fix reveal animation for outgoing calls.

####packages/apps/Settings/
* f17fd9e Settings: fix battery icon in dashboard
* a885d22 WirelessSettings: Remove NFC category if there's no NFC adapter
* 491ae1a Settings: cm-ify wireless settings screen
* 7939cca Fix searched item isn't highlighted
* ce22032 Settings: Fix Crash when switch user
* 50304a0 Settings: fix the "force close" in Settings at monkey-test.
* e1aef2c Settings: Occurred "com.android.phone" force close 9 times at monkey test.

####packages/services/Telecomm/
* 529106c Fix sporadic crashes with MSIM devices and inactive SIMs
* d37a99e Telecomm: Update icon to Material

####packages/services/Telephony/
* eb055fa Telephony: Redirect to roaming SIM network setting(Dual SIM)
* 80416fe EditPhoneNumberPreference: Prevent empty text from being set
* 9022fda Switch back to Auto selection if Manual fail's
* 2ae24ed PhoneApp Crash: Multiple times due to permission issue
* 21bd850 MSIM: Show Enhanced 4G LTE mode option for IMS subscription
* ac96ab8 Revert "Single digit MMI codes invalid." Feijao: Single digit MMI codes are valid when in-call
* 1608ed1 Apply correct theme color to USSD progress dialog.
* b027031 Fix MSIM voicemail notification icons.
* fcc98cb Single digit MMI codes invalid.
* 36673a9 Fix CDMA vs. WCDMA typo in cs translations
* 2d191b7 Fix removal of 'all accounts' preference.
* 49433ec Order SIM accounts properly.
* 245ca39 Telephony: Exit call features if our error is unrecoverable.
* 91d68d8 Remove hard-coded CDMA roaming mode restrictions.
* e12b716 Change string "Cellular" to "Mobile"
* c867378 Fix multiple apn items issue

####system/bt/
* 7924a32 bt: Use HCI H4 HAL for BT SOC ATH3K

####system/sepolicy/
* a35663a Add rules required for TARGET_HAS_LEGACY_CAMERA_HAL1

####vendor/cm/
* 143269c vendor: cm: Move fuseblk to system/sepolicy
* 1bbf3e9 envsetup: block SDCLANG on Darwin for now

####CRDroid Android Nougat source changes of 11-07-2016 End.

11-06-2016
====================

####Device specific Changes of 11-06-2016 Start:

####Device/Quark/
* 191dd65 Quark: overlay enable config_volte_preferred
* 2fc8a89 Quark: add extra formats to compress of load

####Vendor/Quark/
* 1481244 Quark: Update drm prop from shamu
* 011063c Quark: correct atfwd path and update KA add extra volte files

####Device specific Changes of 11-06-2016 End.

***

####CRDroid Android Nougat source changes of 11-06-2016:

####android/
* 10e2a21 manifest: Track system/core and frameworks/native

####device/qcom/sepolicy/
* 8259f14 Merge remote-tracking branch 'caf/LA.BR.1.2.9_rb1.8' into cm-14.1

####frameworks/base/
* b4968cb libhwui: use real-time scheduling

####packages/apps/CMBugReport/
* 4cf7aad bugreport: Fix permission restrictions

####packages/apps/CarrierConfig/
* 0af4ed4 Resolve NZ roaming entry

####packages/apps/Contacts/
* bb83402 [1/2] Contacts: make shapes great again

####packages/apps/ContactsCommon/
* 0da306c [2/2] ContactsCommon: make shapes great again

####packages/apps/Settings/
* 172fc17 Settings:  Fix settings force close in monkey test.
* 8090c4d Settings: "Back" icon not work on Settings-Security-Encrypt phone
* 44b992a Settings: Make APN of CT can be edited and be saved.
* 5899d23 Settings: Fix settings force close in monkey test.
* 849b3e7 Settings: Fix settings force close in monkey test.
* a8ffd2a Settings: Fix settings force close in monkey test.
* ec096e9 Settings: Fix AssertionError in monkey
* f471f56 Settings: Fix SparseArray null pointer issue in monkey issues
* edbadfe Hide the accounts which added for data pack
* fde7002 SAP: Enable 5Ghz AP band option only when a valid country code is received
* 741d8e5 Hide the accounts which added for data pack
* fbc7f18 Settings: The APN cannot be edited after tapping right of APN

####packages/apps/crDroidSettings/
* 5b3ec85 Merge pull request #8 from beroid/7.1
* 69ec650 crDroid: Update RU translations

####vendor/cm/
* 21bf77f overlay: Use pixel wallpaper for very high DPI devices

####vendor/cmsdk/
* f133161 cmhw: Fix boot handling

####CRDroid Android Nougat source changes of 11-06-2016 End.

11-05-2016
====================

####Device specific Changes of 11-05-2016 Start:

####Device/Quark/
* 8fe1a33 Quark: disable config_wifiDisplaySupportsProtectedBuffers not really need it

####Device specific Changes of 11-05-2016 End.

***

####CRDroid Android Nougat source changes of 11-05-2016:

####build/
* 3f9c07a Merge branch 'cm-14.1' of https://github.com/CyanogenMod/android_build into 7.1

####frameworks/av/
* dc61dbf libstagefright: Support for legacy camera/encoder buffers

####frameworks/base/
* 1643065 Optional screenshot type [1/2]
* ea442c5 Merge branch 'cm-14.1' of https://github.com/CyanogenMod/android_frameworks_base into 7.1

####frameworks/opt/telephony/
* a164555 Telephony: handle 3rd party sms apps + 'always ask'

####packages/apps/Dialer/
* da626be Merge branch 'cm-14.1' of https://github.com/CyanogenMod/android_packages_apps_Dialer into 7.1

####packages/apps/Settings/
* 3cae8e1 Merge branch 'cm-14.1' of https://github.com/CyanogenMod/android_packages_apps_Settings into 7.1
* ec024b1 Settings: we do not ship Google Now Launcher wallpapers
* 5056dc9 Merge branch 'cm-14.1' of https://github.com/CyanogenMod/android_packages_apps_Settings into 7.1

####packages/apps/crDroidSettings/
* 3cf8da0 Optional screenshot type [2/2]
* 31d6a03 crdroid: Restore sane colors for now

####packages/inputmethods/LatinIME/
* b36b008 Merge branch 'cm-14.1' of https://github.com/CyanogenMod/android_packages_inputmethods_LatinIME into 7.1

####packages/services/Telephony/
* 52818ad Merge branch 'cm-14.1' of https://github.com/CyanogenMod/android_packages_services_Telephony into 7.1

####system/sepolicy/
* 52a4d3b system: sepolicy: Import fuseblk from vendor/cm

####vendor/cm/
* b0cecb7 Always create a kernel defconfig build artifact
* 21be9ba Revert "overlay: Enable round icon"
* 8ab9e00 Added contributors for vegetalte
* 6ddd835 themes: allow system_server to relabel them dir
* 8614943 Contributors: Add maintainers for BQ Aquaris M5 (piccolo)
* 7f3e6df Contributors: Add maintainer for Alcatel Idol 3
* 5021b23 crdroid v1.1
* 6f9c92c overlay: Enable round icon
* 5313e01 Merge branch 'cm-14.1' of https://github.com/CyanogenMod/android_vendor_cm into 7.1

####CRDroid Android Nougat source changes of 11-05-2016 End.

11-04-2016
====================

####CRDroid Android Nougat source changes of 11-04-2016:

####android/
* 62e7a26 Merge branch 'cm-14.1' of https://github.com/CyanogenMod/android into 7.1

####frameworks/base/
* 86e9bc7 services: battery: Don't blink with an hvdcp charger
* ed33729 Don't crash if print spooler doesn't have location permission.
* 5219705 Don't show quotation marks around Wifi network name in Settings.
* c3e4054 Support enforcing a minimum delay between notification sounds of an app.
* 6226202 (Optionally) allow vibration during priority zen mode.
* a5219a2 Revert "Mms: Fix no ringtone for MT SMS during the call."
* fec9844 Add importance level to block lock screen notifications (fixed) (1/2)

####frameworks/opt/net/wifi/
* 8594d48 wifi: Set the mode at native layer

####packages/apps/AudioFX/
* db8cc15 AudioFX: Fix possible RuntimeException
* a01d9e0 AudioFX: Fix possible NPE

####packages/apps/Dialer/
* 152af85 Dialer: Fix proximity on wake handling

####packages/apps/Settings/
* 5c8f480 Show SIM name as data usage mobile network category title.
* 8071778 Integrate mobile network settings into SIM settings for MSIM.
* c121277 Remove a few MSIM tab hosts.
* 93fb7fd Add setup UI for minimum delay between an app's notification sounds.
* 2d55564 Allow selecting vibration mode during zen priority mode.
* e4edbd0 Add importance level to block lock screen notifications (fixed) (2/2)

####packages/apps/Trebuchet/
* 7b7aab4 Trebuchet: Remove stats/tracking

####system/sepolicy/
* eca2254 Merge branch 'cm-14.1' of https://github.com/CyanogenMod/android_system_sepolicy into 7.1

####vendor/cm/
* 63984ef ambient: Remove from OSS builds
* 1998914 vendor_cm: Vodafone TR: Fix mobile data on first boot
* 26e669b cm: Autodetect SDCLANG in prebuilts/snapdragon-llvm
* 082e0ec extract_utils: Add option to define the certificate for jars

####CRDroid Android Nougat source changes of 11-04-2016 End.

11-03-2016
====================

####Device specific Changes of 11-03-2016 Start:

####Device/Quark/
* 660734b Quark: Update audio config files
* b200c3f Quark: update to the official CM video FIX this commit is need fully test is working git fetch ssh://bhb27@review.cyanogenmod.org:29418/CyanogenMod/android_frameworks_av refs/changes/85/167485/2 && git cherry-pick FETCH_HEAD

####Device specific Changes of 11-03-2016 End.

***

####CRDroid Android Nougat source changes of 11-03-2016:

####android/
* 128fe35 cm: Use CM fork of legacy apache-http library

####device/qcom/common/
* efcb43b extractors: Add origin branches for graphics blobs

####external/DUtils/
* a697dcd DUI: Update kill process logic

####frameworks/av/
* 3ee0862 camera/media: Support for legacy camera HALv1
* 1e7d2ad libstagefright: fix exynos4 camcorder

####frameworks/base/
* b0d33c3 systemui: Fix text view battery style disappearing on lock screen
* 62e94e9 Add option to disable scrolling cache [1/2]
* 0b1cbc3 Base: HeadsUp snooze function [1/2]
* 1212ef4 HeadsUp: add timeout option [1/2]
* 4c9067e Support enforcing a minimum delay between notification sounds of an app.
* b500cd0 Merge branch 'cm-14.1' of https://github.com/CyanogenMod/android_frameworks_base into 7.1
* 9713c0a Add the user set network mode to the siminfo table
* 2cf8ac2 AudioService: allow volume control on analog dock
* 6e1add6 Add Motorola EMU audio dock jack sensing support
* 3aaae37 Add Dock USB Audio Support for Samsung Car / Desk Docks
* 1e0f2cc bootanimation: enable multithread decode by default
* 3998190 SystemUI: grant PACKAGE_USAGE_STATS permission for DUI
* 13bcfcf sysui: Use pixel navbar icons
* 72e49c4 Use correct settings constant for brightness icon

####frameworks/native/
* 28ee195 libui: gralloc1 getphys implementation for samsung OMX

####frameworks/opt/telephony/
* 7dfa69b SubscriptionController: properly detect when MSIM has 1 SIM
* cef16bb telephony: Only set prompt enabled if available subscriptions > 1.
* fa9eead telephony: Workaround default sms sub id not being set.
* 80b9aae telephony: Do not set default subscriptions on shutdown
* af77077 Set default subscriptions when single SIM is available

####packages/apps/CMFileManager/
* 5d00161 Properly upgrade DB.

####packages/apps/DUI/
* b4152fb DUI: Enable PULSE by default
* cee1fa6 Revert "Set default smartbar button animation to Flip [1/2]"

####packages/apps/DeskClock/
* 6846bad Fix copy'n'paste mistake in database creation.

####packages/apps/Dialer/
* fc1d133 Merge branch 'cm-14.1' of https://github.com/CyanogenMod/android_packages_apps_Dialer into 7.1
* f5c0256 Fix AppBarLayout elevation handling.
* e977cac Handle DB upgrade from CM13.

####packages/apps/Settings/
* 357b8f4 Add setup UI for minimum delay between an app's notification sounds
* 71085b1 Merge branch 'cm-14.1' of https://github.com/CyanogenMod/android_packages_apps_Settings into 7.1

####packages/apps/SetupWizard/
* a2e2165 Merge branch 'cm-14.1' of https://github.com/CyanogenMod/android_packages_apps_SetupWizard into 7.1

####packages/apps/crDroidSettings/
* 36da176 Merge pull request #7 from beroid/7.1
* 0ffbf0d crDroid: Update RU translations
* da2802d Add option to disable scrolling cache [2/2]
* a379e5b Settings: HeadsUp snooze function [2/2]
* 4c022c6 HeadsUp: add timeout option [2/2]
* 4c17d0a crdroid: Set icon tint to teal for DUI
* 1fbb8ce Revert "Set default smartbar button animation to Flip [2/2]"

####packages/inputmethods/LatinIME/
* 231c497 Fix send button not being centered for non-standard densities.

####packages/providers/TelephonyProvider/
* 6b8cecc telephony: Fix initial database creation

####packages/services/Telephony/
* 1a1b3cd Allow MobileNetworkSettings to be invoked for selected SIM.

####system/bt/
* a791538 Fix AG API result code to internal result code mapping.

####CRDroid Android Nougat source changes of 11-03-2016 End.

11-02-2016
====================

####Device specific Changes of 11-02-2016 Start:

####Device/Quark/
* dc5d685 Quark: add sepolicy to my app and patch selinux using .sh
* b79016a Quark: Fix some N selinux denials

####Vendor/Quark/
* eea228f Quark: add sepolicy lib and bin
* 6e54d61 Quark: Update my app to fully work on Nougat

####Device specific Changes of 11-02-2016 End.

***

####CRDroid Android Nougat source changes of 11-02-2016:

####android/
* 5186065 Use our fork of jemalloc

####build/
* da989e7 build: Increase diff timeout

####external/jemalloc/
* f96d4f7 Allow devices to specify a default decay time

####frameworks/base/
* f5ed245 DUI: set bar IME hints when we add/change bar
* 623c782 Pixel blue for globalActions silent mode selection indicator
* 21df63b frameworks: fix system server crash
* 52f1e09 Fix to NullPointerException when activity is relaunched
* faa29af Data tile quick toggle: apply the custom behavior also to mini tiles bar
* ef65e7f Fix automatic brightness QS toggle icon
* 93928d2 Merge branch 'cm-14.1' of https://github.com/CyanogenMod/android_frameworks_base into 7.1
* 206d147 Revert "webview_packages: prefer the more powerful webview packages"
* 81e247a Expose call creation time to link call recordings with recent call log (1/2)

####frameworks/opt/telephony/
* 099ccdf Add the user set network mode to the siminfo table

####hardware/ti/omap4/
* 4a0023e camera: switch to Gralloc.allocate and generate unique Id for allocation
* c31e66e gralloc: remove gralloc-overlay, breaks build on cm-14.1

####packages/apps/CMParts/
* f7b14e5 CMParts: New google pixel colors

####packages/apps/DeskClock/
* 0179b3f Provide upgrade path for cm12.1 -> cm13.0

####packages/apps/Dialer/
* 48ccb9c Merge branch 'cm-14.1' of https://github.com/CyanogenMod/android_packages_apps_Dialer into 7.1
* 5226272 Don't use a different call log for MSIM.
* 12bbdb5 Re-add call stats feature.
* bb46078 Update SpinnerContent class from CM 13.

####packages/apps/Email/
* eac3cf6 Fix DB upgrade from CM13.

####packages/apps/Settings/
* 43c890f settings: New google pixel colors
* 2e4a7d2 Merge branch 'cm-14.1' of https://github.com/CyanogenMod/android_packages_apps_Settings into 7.1
* 1deee81 Kill marquee display of app version/package name in app details.

####packages/apps/SetupWizard/
* 3408466 GmsAccount: If there's no network and FRP isn't enforcing, skip GMS

####packages/apps/crDroidSettings/
* c8533ce crdroid: Update colors for DUI

####packages/providers/ContactsProvider/
* e9be98e Ignore old CM13 columns in DB migration.

####packages/providers/TelephonyProvider/
* 4957de9 Add DB upgrade path for SMS/MMS and telephony provider.

####packages/services/Telecomm/
* c0941f5 Honor option to allow vibration during priority zen mode.

####system/sepolicy/
* 473a711 Merge branch 'cm-14.1' of https://github.com/CyanogenMod/android_system_sepolicy into 7.1

####vendor/cm/
* 7ee8492 Merge branch 'cm-14.1' of https://github.com/CyanogenMod/android_vendor_cm into 7.1

####vendor/cmsdk/
* e01237e Add a CMSystemSettingDropDownPreference.
* fbd5dc1 Add option definition for vibration during zen mode.

####CRDroid Android Nougat source changes of 11-02-2016 End.

11-01-2016
====================

####Device specific Changes of 11-01-2016 Start:

####Device/Quark/
* 8db263e Quark: set Stock freq for cpu and gpu I have over/undercloked it

####Vendor/Quark/
* b04a9c6 Quark: iSu 1.4 adapted for Nougat

####Device specific Changes of 11-01-2016 End.

***

####CRDroid Android Nougat source changes of 11-01-2016:

####system/sepolicy/
* 11db560 sepolicy: allow sdcard access via sdcardfs

####CRDroid Android Nougat source changes of 11-01-2016 End.

10-31-2016
====================

####Device specific Changes of 10-31-2016 Start:

####Device/Quark/
* 6e1cd8e Quark: init.clean fix framework path

####Device specific Changes of 10-31-2016 End.

***

####CRDroid Android Nougat source changes of 10-31-2016:

####packages/apps/Eleven/
* 407a867 Fix MediaSession queue handling.

####packages/apps/Settings/
* 84f7013 Settings: Privacy Guard: Fix missing background tab

####packages/apps/Trebuchet/
* 5873d73 Revert "Trebuchet: always set initial wallpaper offsets"

####vendor/cm/
* 2189a2b Enable Root app only as default
* 40b3e60 Add Moto MAXX/Turbo Droid Turbo (quark) maintaner

####vendor/cmsdk/
* c7ecd4d cmsdk: Fix non-triggered ON_DISCONNECT + cleanups

####CRDroid Android Nougat source changes of 10-31-2016 End.

10-30-2016
====================

####Device specific Changes of 10-30-2016 Start:

####Device/Quark/
* 1e872c1 Quark: Fix start of my .sh Selinux is a bitch :/
* 008528f Automatic translation import
* 86e4f71 Quark: init ena state notifier as default
* 6bf2263 Quark: init tune LMK ena Maple IO

####Vendor/Quark/
* 1ee49e0 Correct AppDirectedSMSProxy and Kernel adiutor version
* 9684b1f Quark: add KA by bhb27

####Device specific Changes of 10-30-2016 End.

***

####CRDroid Android Nougat source changes of 10-30-2016:

####frameworks/av/
* e982b9b minijail: allow x86 to use a common mediaextractor cm seecomp policy

####frameworks/base/
* 75ac078 base: update cid adb icon (again)
* 6effdfd Status bar: Add HSPA+ icons
* 0c9a07d Revert "core: Add support for more webviews"
* 91d14a6 Core: Use ro.build.date to signal mIsUpgrade
* 5be70af Make Network traffic meter smaller
* 0e9dc81 Update screenshot notification icon
* 0fc8093 Enqueue download request might fail and cause NullPointerException
* dd777cc Add handling SQLiteDatabaseCorruptException.
* e9525df frameworks: squash of leak & race fixes
* 5ef92fb Skip uninstalled package for getPackagesForUid()
* 4a786d1 Fix type casting for broadcast delay with service
* 467957e Fix batterySendBroadcast not synchronized issue.
* 9cb5b43 Fix system_server crash issue.
* 84785f6 Fix missing dependency on R.java
* 16c58b0 Fix dangling ellipsis state
* e886474 base: add CPU info overlay [1/2]
* fcc4707 sysui: New google pixel colors

####hardware/intel/common/utils/
* aa52dde isv: backport support for zenfone 2 LP BLOBS

####hardware/libhardware_legacy/
* 2cf952c insmod: Add support for kernels that don't have finit_module

####packages/apps/Dialer/
* 433fca9 incallui: remove qti framework dependency for DSDA

####packages/apps/Settings/
* 5993801 Add CPU & RAM info.

####packages/apps/crDroidSettings/
* 653271a Merge pull request #6 from beroid/7.1
* 6e74ed3 crDroid: Update RU translations
* dc98afe crdroid: add CPU info overlay [2/2]

####system/sepolicy/
* ad7c631 sepolicy: Fix android beam image transfer

####vendor/cm/
* 9fcd3c6 webview_packages: prefer the more powerful webview packages

####CRDroid Android Nougat source changes of 10-30-2016 End.

10-29-2016
====================

####Device specific Changes of 10-29-2016 Start:

####Device/Quark/
* 330e720 Quark: init active adreno_idler at boot complete
* 2713d38 Quark: overlays enable wifiDisplaySupportsProtectedBuffers testing
* d0ecb96 Quark: Fix video recording depends on this commit

####Vendor/Quark/
* e4a8045 Quark: correct Turbotoast app

####Device specific Changes of 10-29-2016 End.

***

####CRDroid Android Nougat source changes of 10-29-2016:

####art/
* 450ad94 Fix build on XCode 8 w/OSX 10.12 SDK

####build/
* b35b9a2 build: Remove Pico TTS
* fab9b84 Merge branch 'cm-14.1' of https://github.com/CyanogenMod/android_build into 7.1

####frameworks/base/
* 25e41d4 [2/2] Allow navigation bar home actions to be configurable
* 557684a Merge branch 'cm-14.1' of https://github.com/CyanogenMod/android_frameworks_base into 7.1
* ab82c03 SystemUI: Implement hidden and text battery styles
* 7d30ec3 SystemUI: Implement battery level text customisations
* e394c67 Set default navbar height to 80 [1/2]
* e6c5b40 SystemUI: tuner: Remove battery preference
* 3bf4c03 base: Set animation scaling to 0.6
* 15391d8 Merge branch 'cm-14.1' of https://github.com/CyanogenMod/android_frameworks_base into 7.1

####hardware/libhardware/
* a4fa745 gralloc1: getphys implementation for samsung OMX

####hardware/qcom/wlan-caf/
* d003010 wcnss-service: Enable and fix -Werror build

####packages/apps/CMFileManager/
* c21cf96 CMFileManager: Save history records when quitting

####packages/apps/CellBroadcastReceiver/
* 0442952 Cleanup for translations

####packages/apps/DUI/
* 2108ee7 Set default smartbar button animation to Flip [1/2]

####packages/apps/Settings/
* 89eac04 Settings: Move advanced reboot and root access pref above
* 985b505 Settings: Disable OTA and remove demo mode
* f8bdf4d Settings: Improve sanity of animation seekbar
* 9449cc7 Merge branch 'cm-14.1' of https://github.com/CyanogenMod/android_packages_apps_Settings into 7.1
* 1ab89af Fix regulatory mismerge in manifest
* 7851d52 Add back increasing ring feature (2/3).

####packages/apps/crDroidSettings/
* 0abef11 crdroid: Hide unavailable battery styles for now
* 2edd06d crdroid: Bring in CM battery styles
* 59cca16 Enable PULSE visualizer by default
* 8a84b1d Set default navbar height to 80 [2/2]
* 6d0ab8f Set default smartbar button animation to Flip [2/2]

####CRDroid Android Nougat source changes of 10-29-2016 End.

10-28-2016
====================

####Device specific Changes of 10-28-2016 Start:

####Device/Quark/
* e004c18 Quark: Update OpenGLES version 3.2 Shamu adreno files and Nougat fully support it now
* 7297ec5 Quark: disable lpcm media profile
* 60b96dc Quark: cleanup SystemUI overlay
* 40fa135 Quark: fix cmaction

####Vendor/Quark/
* b54db84 Quark: update ATFWD and correct libmm-qcamera path

####Device specific Changes of 10-28-2016 End.

***

####CRDroid Android Nougat source changes of 10-28-2016:

####android/
* b9a6166 Merge branch 'cm-14.1' of https://github.com/CyanogenMod/android into 7.1
* 056f369 cm: Remove AndroidAsync dependency
* 966b2f5 manifest: Track dialer and messaging

####build/
* d83e69d build: Fix LOCAL_PROTOC_OUTPUT
* 344f7fb Use Google Nexus Audio Files [2/3]

####external/DUtils/
* 100abe6 Update for 7.1

####external/koush/ion/
* 14d5d87 ion: Mavenize
* ca0316b Revert "prep for build"
* 0bbdd5c Ion: Ignore get exif rotation exception
* 3a0af6d Ion: Add .flv file type
* 7ffcd74 Ion: Update mediafile to match mediastores BMP entries
* e13eabd Ion: Support exif rotation when using deepzoom
* b7fedb1 Get building with android studio
* 188176c Updated for SDK builds
* 16af739 Ion: Update supported media types
* 387c9e1 Ion: fix build for GalleryNext
* 0d6edc5 Disable spdy

####external/uicommon/
* f465bc6 uicommon: Fix getAnimatorSetViaReflection UI usage

####frameworks/base/
* 52ba095 Use Google Nexus Audio Files [1/3]
* a345b1b Remove remnants of CAF's custom reboot option
* a0e6ee7 Merge branch 'cm-14.1' of https://github.com/CyanogenMod/android_frameworks_base into 7.1
* 30cb983 Update reboot action name
* 7cce881 Breathing Notifications [1/5]
* 234a6a2 Enable advanced power menu
* a1ca292 Repurpose SystemUI tuner for crDroid Settings
* 52d0553 Add PIE 3.0 [1/2]
* f24ca93 Add EdgeGesture service
* 4064beb Add Status Bar Ticker [1/2]
* 56096e5 Add BatteryBar customizations [1/2]
* 95e8bcd base: Fix compilation without SystemUI Tests
* 1078e34 PM: Signature spoofing [1/2]
* 32778e0 QS: Add Navigation Bar Tile
* 9fce1b3 DUI: Remove screenrecord [1/2]
* c435f89 Recents: Don't show alternate recents when task is locked
* 4e5105a DUI: Initialize package monitor class
* 880e09a DUI: Initial DUI checkin for N

####hardware/qcom/bt-caf/
* 6bd5eef libbt-vendor: Add kernel header dependency
* 1da2413 Bluetooth: load btaddr from NV if QCOM_BT_USE_BTNV is set

####packages/apps/CMFileManager/
* 9ba628b CMFileManager: Remove top & bottom padding in FS info dialog
* 6a044ae CMFileManager: Modify disk usage graph's layout

####packages/apps/CMParts/
* fcd2575 Merge branch 'cm-14.1' of https://github.com/CyanogenMod/android_packages_apps_CMParts into 7.1
* 4b0ce9c Update reboot action name
* d552891 CMParts: Remove Status bar option from dashboard

####packages/apps/DUI/
* ec5c9dd DUI: Modify fling logo

####packages/apps/Dialer/
* e5cfa52 Breathing Notifications [3/5]

####packages/apps/Messaging/
* 1b73a23 Breathing Notifications [4/5]

####packages/apps/Settings/
* c6d1c64 Merge branch 'cm-14.1' of https://github.com/CyanogenMod/android_packages_apps_Settings into 7.1
* 77f57d0 Show full proc/version information
* b13af1a Enable Dev options by default
* 4757c32 Fix two same BT devices are shown
* 22e617f Add fastscroll to the Manage applications screen
* fd0daa3 Remove longpress kill option
* 3a049f6 DUI: Remove navigation from Dashboard
* a50a59f DUI: Initial N checkin
* 18a3971 Keyguard: Forward port lockscreen quick unlock (2/2)
* 1e636f2 Add ability to permanently hide apps from recents [3/3]
* a14ef1d Remove dashboard tile summaries [2/3]

####packages/apps/crDroidSettings/
* 2f62756 crdroid: Clean up seekbar preference
* 4c87dad Fix seekbar attribute grabbing
* e33f1b8 Merge pull request #5 from beroid/7.1
* d9e3753 crDroid: Update RU translations
* 127dfae Breathing Notifications [5/5]
* 08627da crdroid: Update navbar string and icon
* 833004d crdroid: Clean up expanded desktop

####packages/services/Telephony/
* f028577 Breathing Notifications [2/5]

####vendor/cm/
* 712f8fc Use Google Nexus Audio Files [3/3]

####CRDroid Android Nougat source changes of 10-28-2016 End.

10-27-2016
====================

####Device specific Changes of 10-27-2016 Start:

####Device/Quark/
* 98f561d Quark: Update property for inverse mounted panel
* 8661048 Quark: cmactions remove duplo entry
* 1f6f6ee Quark: thermal-engine back to vendor/bin
* 39014f4 Quark: don't build shim for now
* 3f6ad93 Quark: mkbootimg, compress recovery and boot ramdisks with lzma
* 9623a4d Quark: Disable live display by default
* 1d36c40 Quark: Update SystemUI overlays
* 4be3c7f Quark: Disable CDMA provisioning
* 36c5c97 Quark: Add vulkan features
* 5ffb875 Quark: Add device hardware info
* fcbe6f6 Quark: init update for N... testing don't know if builds, if builds and boot, if boot and works, if works and I can have free wifi everywere :wink: use other Moto devices as base

####Vendor/Quark/
* 3dec534 Quark: correct atfwd out path
* 8d476d2 Quark: thermal-engine back to vendor/bin
* 89665a7 Quark: Update app and ims files from shamu
* 656bc89 Quark: update thermal-engine from shamu
* 7c419b6 Quark: update adreno from shamu

####Device specific Changes of 10-27-2016 End.

***

####CRDroid Android Nougat source changes of 10-27-2016:

####android/
* 3f4c6a8 manifest: Track telephony service

####bionic/
* 47cf20a Revert "bionic: Registration of trapping calls during libc initialization"

####build/
* f698e0a Merge branch 'cm-14.1' of https://github.com/CyanogenMod/android_build into 7.1

####device/qcom/sepolicy/
* 7e2df7f sepolicy: qti-testscripts will be foward-declared in system/sepolicy

####frameworks/base/
* a34d78a Revert "Runtime toggle of navbar"
* 15724b1 crDroidLogo: Hide left logo while on keyguard
* a5add4c 'Do not disturb' add 15 min Steps and up to 14 Hours
* 4fd956f Fix NPE in BaseStatusbar in onListenerConnected
* 94e9bb4 Fixes the system server crash issue caused by uncatched exception.
* 2be0682 Deadlock in PackageInstallerSession
* a627b16 Show infinity for large notification counts
* 36566c9 Status bar: Update notification count icons
* 10b6fd8 Make PIN/password failed attempts dialog non-cancelable
* 24c9059 Keyguard: Forward port lockscreen quick unlock (1/2)
* 148bfeb Custom QS rows/columns [1/2]
* af42e8d Custom small QS tiles [1/2]
* 1af2d89 QS WiFi easy toggle: if enabled, long press for detail view
* d8c25ca QS BT easy toggle: if enabled, long press for detail view
* ef2c093 crDroid logo in statusbar [1/2]
* 93f1f5f Double tap to sleep anywhere on the lock screen [1/2]
* a409220 Max Lockscreen Notification count [1/2]
* 8893516 Immersive Recents [1/2]
* d9ad95b Add ability to permanently hide apps from recents [1/3]
* 2cbff7f StatusbarHeader: make elements long clickable
* 731d85d Customizable lockscreen shortcuts [1/2]
* b2aa79d Lockscreen: Add timeout and instant lock option to slide lock (2/2)
* 0aa38f6 Add option to hide lockscreen clock, date & alarm text [1/2]
* bf1a823 fb: less notifications sound (1/2)
* 1ab0f71 Add support to disable immersive messages [1/2]
* fa3eb37 Add support for force expanded notifications [1/2]
* 8287661 base: Fix easy toggles [1/2]
* 758aae7 Data tile: make it customizable by the user [1/2]
* ffd7c23 Add BT easy toggle [1/2]
* 7e55c39 Add WiFi easy toggle [1/2]
* 974f1bb Add Haptic Feedback to QS tiles [1/2]
* aa91763 Fix single action power menu issue
* 47b4663 Do not start music app when headset is unplugged
* 9cda0db AudioService: launch default music player on headset connect [2/2]
* f26e224 Scroll: modified velocitytracker
* 6bfdca7 FWB: Ability to hide superuser status bar icon [1/2]
* a785de6 Base: Hide power menu on secure lockscreen [1/2]
* 1e8e789 Longpress power lockscreen torch [1/2]
* 9006985 Remove dashboard tile summaries [1/3]
* 7e2b7a1 Live Volume Steps [1/2]
* 2042226 FWB: Disable/Enable screenshot sound [1/2]
* 374ffee Disable Lockscreen Media Art [1/2]
* fbbd404 QS auto brightness toggle rework
* adde67e Add OmniSwitch as option for default recents [1/2]
* 45537a4 Settings: Disable suggestions [2/3]
* b17108a Add option to disable auto brightness icon in brightness slider [1/2]
* 047c9fa Add auto brightness toggle to Quick Settings
* 81577ba Statusbar Network Indicators [1/2]
* 2467d39 base: Add metric for crDroid Settings
* 8347340 Avoid automatically mirroring Drawable of CustomTile
* 9197227 QS: Add LTE tile [1/2]
* 33c7f70 QS: Add NFC tile
* 9f6baee Add longpress action for caffeine tile
* 0534549 Fix memory leak of Dnd tile
* 4dd336f QS: Expanded Desktop Tile Reloaded
* aa0b650 Add Caffeine QS Tile
* d4200b4 Add IME selector QS Tile
* 89bc6d2 Add Music QS Tile
* 0272b0c Add USB Tether QS Tile
* b12224a Add Reboot/Recovery QS Tile
* bceb1d9 Add Sync QS Tile
* 38c33ed Add adb over network QS Tile
* 8a26630 Add Screenshot QS Tile
* 80967f9 Add Expanded Desktop QS Tile
* e5bf645 Add metrics constant for Quick settings tiles
* de7a76b fix mistaken check of mScreenBrightnessDarkConfig
* ad68be6 Fix the inconsistence between ProcessRecord and BroadcastQueues
* f7f063c Resolve deadlock between ActivityManagerService and PowerManagerService
* 0103a57 Fix deadlock b/w ActivityManagerService and MediaSessionService
* 5decd89 Reset killed flag at attachApplicationLocked
* 2a6effb fix wrong algorithm in WifiPowerPerPacket()
* b56d449 fix NullPointerException in RegisteredServicesCache
* 9461170 Delete Visualizer before lpJniStorage
* e534f72 Clear pending activity launches when force stop package
* 9759d22 Provide synchronization to setview to avoid NPE
* ec83e86 Remove synchronization from getCurrentInputMethodSubtype()
* d586535 Fix inconsistant display number format issue in Messaging application
* 169ef6c Remove freezing window to fix UI freezing issue
* be4534a Handle ActivityNotFoundException for contacts activity
* 55146a3 Define priority for callerinfo selection
* 6ba95bf Update cached buffers in async mode
* f64c33f Prevent IndexOutOfBoundsException
* ebcb1af Fix to avoid UI freeze issue
* 03ebf58 Fix NPE in TextUtils
* 06b38aa Handle IllegalStateException from Surface.lockCanvas
* 15b9850 Fix ListView is not scrolled properly with arrows
* c851b3c Handle NPE due to threading race
* 051b58d Fix NPE in updateEmptyShadeView() upon screen rotation
* 3f3a0f8 Handle IllegalArgumentException
* 74a0fbd Fix the NullPointerException
* 396c401 frameworks: Fix keyboard layout notification missing issue
* 6ce3206 Fragment animations are not being saved across configuration changes
* cba8f2d frameworks: Fix Bluetooth OOB pairing not working for unseen devices
* 9d6829a frameworks: Fix static analyzer warnings.
* 65ee703 frameworks: Check lock code exists before approving CA certs
* bd9fdee base: longpress on user-expanded notification collapses it
* 256480e Fix WallpaperManager APIs
* 0b88e8e Skip unnessary ANR when process already died.
* a3ad169 Skip ANR for processes that have been killed
* 6cf26b3 Fix for Recents not launching on menu press when date is set in past
* 88f9ed9 Fix for reboot due to Volume State not updated in callback
* b8f8f55 Fix previous app displaye on back key press
* f77ffd5 Fix for wallpaper flicker on bootup on some targets
* 7053b2c Frequently used OpenGL ES methods whitelisted for fast JNI path
* b48fe33 Fix split-screen flash issue
* d041c58 IndexOutOfBoundsException observed in ProcessStats
* ebde40f Tethering: check if configManager is null
* e657134 Avoid infinite relaunch ResolverActivity if no default home.
* 1c8df14 When handling voice key, it may cause deadlock.
* a22859c Fix Photosphere/Camera FCs
* 1232701 Fix for google backup and restore
* 33104f5 bootanimation: Call eglReleaseThread in threadLoop
* 1a29c9f Fix problem with BootAnimation exit
* 77ada1e Toast long timeout fix
* 5f73129 Allow SetupWizard to do WiFi scans if location off
* 98ee2e1 frameworks: Update time_zones_by_country.xml / delete unused files
* 81fc6e5 frameworks: ScrollView.SavedState toString fix
* 5ce705e Fix illegal argument exception when take picture.
* a8c13f3 frameworks: fix persistent process is killed and restart again and again
* cd85272 SettingsProvider: Update icon.
* 178777a Notifications: Materialize missed calls icons
* 8ff9f6c Enable non-market apps install by default, disable verifier
* 17953b4 Adjusted animation timing
* 90f9872b Fix crash due to null pointer exception.
* a72c692 Fix crash by IllegalStateException in sendAccessibilityEvent
* a9a5402 potential GraphRunner leak in camera effects
* 8666726 Fix potential heap memory leakage.
* 1db8284 Show icon of package associated with Toast
* 4e5e7f1 Fix thread race caused double free issue.
* d681114 base: Change toast frames color to some better look ones
* b784eff Fix crashes after notifying bad notification
* 52d2218 Avoid the system server hang forever.
* bbe56b4 Modify the case in adjustFocus when the mFocusedActivity is null
* 66cd3a5 Base: fix facelock crash when lock screen is disabled
* 25f273c MTU should be 1358 as per 3GPP standards, especially for LTE radio interfaces.
* fa026bf Fix memory leak in MediaScannerConnection
* 3b63c50 Sometimes property service is slow to respond
* fa8ff35 Fix DismissView cannot be clicked sometimes after boot
* d4603a7 fix wrong algorithm in getMobilePowerPerPacket()
* 11996ef SystemUI: Tiny expanding improvement
* 97622aa hwui: Fix the length of partial updates system property
* eb3ec3c Fix window animation flash issue
* 453de35 SystemUI: disable statusbar time refresh when screen off
* caea81a Keyguard: don't refresh ui when screen off
* 0ce323f sqlite query perf: try to avoid getCount()
* a7b24a5 sqlite query perf: clean up in-flight statements on cursor close
* fe57ba1 sqlite query perf: try to reuse in-flight statements
* 6cec67d sqlite query perf: better window selection in common case
* 72d1caf SystemUI: hide navigation bar faster in SetupWizard
* 6a5b067 Speed up the volume panel timeout
* 327cee5 Allow Python Versions Higher than 2.6
* 09b2e52 Improve scrolling cache
* a6c1e17 base: Turn off some debugs
* f35fb68 base: Speed things up
* 0cbcba5 aapt: Default to 0 compression ratio
* 8110026 webview_packages: prefer the more powerful webview packages
* 9ba6033 Revert "base: cm-iy adb notification icon"

####hardware/ril-caf/
* ecb9a98 Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/hardware/ril into HEAD

####packages/apps/CMParts/
* e9ff37b Remove Navbar stuff and adapt HW keys switch for DUI

####packages/apps/Settings/
* 440607f Always show screen on time
* 8c69f9e settings: Initial prep for crDroid Settings
* 69b8df5 Settings: set animation seekbar min value to o.2
* 3be750e Settings: Use seekbar to allow setting arbitrary animation values
* d09623e Fix displaysettings after 4b0a863
* 678c796 Add more to crdroid about section
* 223d846 DeviceInfo: Fix crdroid version value lookup
* cf936ca Settings: About crDroid and changelog [SQUASH]
* 1292135 Revert "Settings: Add CM Updater"
* 26ce34c Revert "settings: Add contributors cloud to device info"
* 11af04b Add crdroid into proguard.flags
* b4fc0b0 Change MODVER to crDroid

####packages/apps/crDroidSettings/
* aa999b7 Merge pull request #4 from beroid/7.1
* 8f64a2e crDroid: Update RU translations

####packages/services/Telecomm/
* 518157a Expose call creation time to link call recordings with recent call log (2/2)
* d3a97e2 Add back increasing ring feature (3/3).

####packages/services/Telephony/
* aeed09f CarrierSelection: do not run a search when entering fragment
* b9a4803 Add padding between dial button and dialpad
* c647baf Telephony: Remove persistent voicemail notification
* 5967f4d QS: Add LTE tile [2/2]

####system/sepolicy/
* 479f6bb Merge branch 'cm-14.1' of https://github.com/CyanogenMod/android_system_sepolicy into 7.1
* 94f7d91 sepolicy: Forward declaration of qti-testscripts domain

####vendor/cm/
* d6c5447 vendor: Build utils library and add as boot jar
* c57df12 vendor: Add OmniSwitch
* a8add35 overlay: Enable toggling night light
* ea7f402 overlay: Disable livedisplay by default
* 855cffd overlay: Update globalActionsList to add restart option
* ae7205b vendor: Add maintainers list
* ce6d812 cm: overlay: Use restart action
* 43ffc09 Merge branch 'cm-14.1' of https://github.com/CyanogenMod/android_vendor_cm into 7.1

####CRDroid Android Nougat source changes of 10-27-2016 End.

10-26-2016
====================

####CRDroid Android Nougat source changes of 10-26-2016:

####android/
* be3cbfb manifest: Track crdroid projects separately
* 1aa7144 More fixes for cm-14.1
* 06d131f Use the CM fork of invensense
* da59644 Use correct branch in cm-14.1
* 7b9ccd6 cm-14.1

####bootable/recovery/
* 717b26f Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/bootable/recovery into 71

####build/
* a05eac5 Merge branch 'cm-14.0' of git://github.com/CyanogenMod/android_build into HEAD
* d299464 Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/build into cm-14
* 4922d9e build: change changelog txt name
* 8521557 build: allow kernel to ALL_PREBUILT
* 60850e0 build: Set build description to build id
* c9d27f6 Add changelog generator (3/3)
* 0922474 crdroidify
* ec1d442 Revert "build: Always run checkapi when building system image"
* 74fc6ae Revert "build: Enforce checkapi-cm on system image gen."
* 7b2c37e Revert "build: Re-add I_WANT_A_QUAIL_STAR"
* be8e5eb Revert "Add WITHOUT_CHECK_API guard around checkapi"
* 69ece00 Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/build into cm-14

####frameworks/av/
* 086b70f Merge branch 'cm-14.0' of git://github.com/CyanogenMod/android_frameworks_av into HEAD
* c322399 libcameraservice: Don't pass NULL args on setCallbacks call
* b2bb936 Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/frameworks/av into cm-14.0

####frameworks/base/
* 38b8a90 Revert "Add new importance level for blocking lock screen notifications (1/2)"
* e139503 Fix animation sequence for upload tasks
* e8dba66 Hide QS customizer correctly
* 6d76430 Merge branch 'cm-14.0' of git://github.com/CyanogenMod/android_frameworks_base into HEAD
* 15a87ff display: Fix crash when no display modes present on HWC2
* b0ff45e systemui: Compilation fixes
* b7ceb61 Forward port Samsung STK support (frameworks/base)
* 7ccc672 systemui: Compilation fixes
* c9e2fa9 Revert "Wifi: Introduce additional APIs to support STA + SoftAp concurrency"
* 1d9bcaf Misc compilation fixes
* fc24ab3 SystemUI: navbar dpad fixes
* 532e8c2 Global actions: fix airplane mode switch for MSIM
* a9931cb Add new importance level for blocking lock screen notifications (1/2)
* 8571b32 base: show bluetooth battery status when available
* 984794a am: Remove launch boosts
* da2b1f8 Revert "Revert "Change the routing path of bluetooth headset connections.""

####frameworks/native/
* 12f5891 surfaceflinger: Fix crash when setting priority

####frameworks/opt/net/wifi/
* 6ec1171 WifiController: Update usage of WiFi lock management

####frameworks/opt/telephony/
* 831317a Merge branch 'cm-14.0' of git://github.com/CyanogenMod/android_frameworks_opt_telephony into HEAD
* 80b8461 telephony: More build fixes
* 83aba1a Revert "IMS: Update VoLTE, VoWifi icons based on IMS capabilities"
* 3ec6a0c Revert "Support for emergency redial in multisim"
* 8297114 Revert "Telephony: Add CallFailCause values for clear code."
* 0d4514f Revert "Telephony: Generic Blacklist support (5 of 5)"

####frameworks/support/
* 44b8ad6 Factor out preference-in-storage check to overridable method.

####hardware/qcom/keymaster/
* b156d29 Disable ION_HEAP_MASK_COMPATIBILITY_WA on Sony 3.10 Kernel

####packages/apps/Bluetooth/
* d8e9445 Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/packages/apps/Bluetooth into 71

####packages/apps/CMFileManager/
* de844c2 Revert "CMFM: Fix landscape/rotation issues in file system info dialog"
* f35a631 CMFileManager: Show loading dialog while loading files
* e339f3e Show message to user when toggling word wrap mode
* c53dafc CMFileManager: Do not create multiple action dialogs
* e62ef71 CMFileManager: Refresh the disk usage graph when layout size change
* 5c14f64 CMFileManager: Remove shortcut option for secure folders
* 7fd6ba8 Fix rename of files ending with . on sdcard

####packages/apps/CMParts/
* 3cfab45 cmparts: Fix power menu options
* 8d61bdb cmparts: Use GLOBAL_ACTION_KEY_RESTART

####packages/apps/CellBroadcastReceiver/
* c5f8a98 Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/packages/apps/CellBroadcastReceiver into 71

####packages/apps/Dialer/
* 392cf1e Merge branch 'cm-14.0' of git://github.com/CyanogenMod/android_packages_apps_Dialer into HEAD

####packages/apps/Launcher3/
* 7e1549e Rename to crDroid Home
* dbf5d27 Put some SNAP into it!
* dd55629 Materialize Launcher3's settings

####packages/apps/OmniSwitch/
* 52c8567 OmniSwitch: catchem all

####packages/apps/Settings/
* 9d5f6f8 Revert "Add new importance level for blocking lock screen notifications (2/2)"
* e502b27 Merge branch 'cm-14.0' of git://github.com/CyanogenMod/android_packages_apps_Settings into HEAD
* 98fd7df settings: Kill night mode if we have LiveDisplay
* 626be33 settings: Unbreak settings
* 9ec0549 Revert "Settings: Add enable/disable 4G settings."
* 4b0a863 settings: Cleanups
* 11cee81 Revert "Wifi: Add support for STA + SoftAp concurrency."
* 1f9b8c5 Revert "Settings: porting N code"
* 67ab9af Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/packages/apps/Settings into 71

####packages/apps/SetupWizard/
* 4c6b484 Bring SetupWizard to our side!

####packages/apps/crDroidSettings/
* c93d271 Add PIE 3.0 [2/2]

####packages/inputmethods/LatinIME/
* 3d7914b Fixing layouts and adding 5th row to QWERTZ.
* 760be25 Add 5th number row to keyboard.

####packages/providers/ContactsProvider/
* e9eb169 Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/packages/providers/ContactsProvider into 71

####packages/services/Telecomm/
* 16d9f11 Merge branch 'cm-14.0' of git://github.com/CyanogenMod/android_packages_services_Telecomm into HEAD
* 1269906 Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/packages/services/Telecomm into 71

####packages/services/Telephony/
* 68cd0f7 Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/packages/services/Telephony into rb
* 2e37d88 Revert "Voice Privacy Icon Support for CDMA."
* 2cde61d Revert "Telephony: Return the correct res id for text and tone"
* 87f8405 Revert "Emergency Number Implementation"
* 6848999 Revert "Telephony: Break qti-telephony-framework dependency"

####system/bt/
* ce1c332 Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/system/bt into 71

####system/netd/
* a97730b Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/system/netd into 71

####system/sepolicy/
* 1e9f95e sepolicy: Allow platform_app to run su_exec() (1/2)
* 421210f sepolicy: Allow system_server to run su_exec() (1/2)
* a0bc2ad sepolicy: Allow system_app to run su_exec()
* d9276cf sepolicy: Allow remount /system
* 2b7b434 sepolicy: Additional userdebug/eng restrictions for 7.1

####vendor/cm/
* 36ae30b cm: mka nicer
* e483101 Follow FBE refactoring.
* 2fd50c4 Merge branch 'cm-14.0' of git://github.com/CyanogenMod/android_vendor_cm into HEAD
* 4d756d1 vendor: Install Adaway as system app
* 2aa1312 overlay: Add icons for messaging and gallery
* 5e75d5c Prevent compiling SystemUI tests
* 98628bf vendor: Allow platform_app to run su_exec() (2/2)
* 5906fc0 vendor: Allow system_server to run su_exec() (2/2)
* e77783b vendor: sepolicy: Allow system_app to run su_exec()
* 407da1b vendor: remove adb secure for sony targets
* 991428c Vendor: Changelog (2/3)
* e8c62f1 Add changelog generator (1/2)
* 62c1163 vendor: crDroidify
* 89450fb More 14.0 -> 14.1 changes
* 13512fb backuptool: /system/addon.d explicit creation
* 97b035d envsetup: dopush: fix finding files to be pushed with ninja
* 2be9cac envsetup: dopush: allow (symbolic) host names for adb connect
* 299137f envsetup: dopush: fix test if device is in recovery
* 7d4f0f2 cm: We are cm-14.1

####vendor/cmsdk/
* 9705424 cm: Fixes for 7.1

####CRDroid Android Nougat source changes of 10-26-2016 End.

10-25-2016
====================

####Device specific Changes of 10-25-2016 Start:

####Vendor/Quark/
* 28c13ee Quark: up turbotoast to the latest V

####Device specific Changes of 10-25-2016 End.

***

####CRDroid Android Nougat source changes of 10-25-2016:

####android/
* 7d087c7 Update manifest for 7.1.0_r4

####art/
* ddb5a3c Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/art into cm-14

####bionic/
* d51d721 Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/bionic into 71

####build/
* a9e6f6f NDE63X

####dalvik/
* 0364206 Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/dalvik into cm-14

####development/
* f5d1658 Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/development into cm-14

####external/boringssl/
* 57957fc Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/external/boringssl into 71

####external/icu/
* 53dca4d Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/external/icu into 71
* d4703ae Revert "icu: Regenerate ICU data"

####external/iproute2/
* 29c0e98 Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/external/iproute2 into 71

####external/libhevc/
* f8060d4 Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/external/libhevc into 71

####external/libnfc-nci/
* 75bb196 Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/external/libnfc-nci into 71
* cb82243 Revert "libnfc-nci: Add NXP chip type disambiguation"

####external/libselinux/
* 3c303df Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/external/libselinux into 71

####external/okhttp/
* 50235c8 Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/external/okhttp into 71

####external/skia/
* 6da8bae Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/external/skia into 71

####external/tinyalsa/
* 7dcd77f Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/external/tinyalsa into 71

####external/wpa_supplicant_8/
* f953a5b Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/external/wpa_supplicant_8 into 71

####frameworks/av/
* 7321305 Revert "libstagefright: Avoid negative values for cttsOffsetTimeUs"
* 125632a Revert changes for temporal layer encoding
* e5d7431 Revert "IMediaSource: add check before calling readMultiple"

####frameworks/base/
* 4d3fd15 Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/frameworks/base into cm-14.0
* 730d4ea Revert all CAF network indicator stuff.
* 85582013 Revert "BootAnimation: Play boot/shutdown animation and music"
* 9fd3d62 Revert "telephony: Make the disconnect cause distinguishable"
* 13051b7 Revert "Framework: Generic Blacklist support (4 of 5)"
* 5bd8096 Revert "Synchronize access of mSubscriptions and fix NPE"

####frameworks/native/
* ae1d7e2 Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/frameworks/native into cm-14

####frameworks/opt/chips/
* 51290b6 Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/frameworks/opt/chips into 71

####frameworks/opt/datetimepicker/
* 57bf07b Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/frameworks/opt/datetimepicker into 71

####frameworks/opt/net/ims/
* 3a17110 Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/frameworks/opt/net/ims into 71

####frameworks/opt/net/wifi/
* 3aceede Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/frameworks/opt/net/wifi into 71
* 9043484 Revert QCOM changes in favor of AOSP implementations.

####frameworks/opt/setupwizard/
* c5327a2 Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/frameworks/opt/setupwizard into 71

####frameworks/opt/telephony/
* 0314807 Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/frameworks/opt/telephony into 71

####hardware/broadcom/libbt/
* 931b403 Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/hardware/broadcom/libbt into 71

####hardware/broadcom/wlan/
* e5c5039 Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/hardware/broadcom/wlan into 71

####hardware/cyanogen/
* 7d48182 livedisplay: Minor cleanups

####hardware/intel/common/utils/
* 5b8d193 Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/hardware/intel/common/utils into 71

####hardware/libhardware/
* f305386 Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/hardware/libhardware into 71
* 0d76048 Revert "BT-HFP: HFP1.7 AG support"

####hardware/libhardware_legacy/
* 9251408 Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/hardware/libhardware_legacy into 71

####hardware/qcom/bootctrl/
* 2100e44 Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/hardware/qcom/bootctrl into 71

####hardware/qcom/bt/
* 35610e0 Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/hardware/qcom/bt into 71

####hardware/qcom/camera/
* b89e788 Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/hardware/qcom/camera into 71

####hardware/qcom/display/
* bcf7987 Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/hardware/qcom/display into 71

####hardware/qcom/gps/
* 63d296c Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/hardware/qcom/gps into 71

####hardware/qcom/keymaster/
* 0655980 Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/hardware/qcom/keymaster into 71

####hardware/qcom/media/
* 4155a6b Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/hardware/qcom/media into 71

####hardware/qcom/wlan/
* ed62a2f Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/hardware/qcom/wlan into 71

####hardware/ril/
* 235a464 Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/hardware/ril into 71

####libcore/
* f699d69 Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/libcore into 71

####packages/apps/Bluetooth/
* a0581a4 Revert "BT-HFP: HFP1.7 AG support in app."

####packages/apps/Camera2/
* 24ccd9d Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/packages/apps/Camera2 into 71

####packages/apps/CarrierConfig/
* e2f8692 Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/packages/apps/CarrierConfig into 71

####packages/apps/CellBroadcastReceiver/
* 1989b2c Revert "WEA: Audio signal sequence for Wireless Emergency Alerts."
* 2a236c0 Revert "Remove prefences on cell broadcast settings."
* d177312 Revert "Configure the channel for customized UI"

####packages/apps/CertInstaller/
* 70f3d6d Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/packages/apps/CertInstaller into 71

####packages/apps/Contacts/
* e37557a Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/packages/apps/Contacts into 71

####packages/apps/ContactsCommon/
* 2f65746 Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/packages/apps/ContactsCommon into 71

####packages/apps/DUI/
* e957a4d fling: use our own logo

####packages/apps/DeskClock/
* 54d29be Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/packages/apps/DeskClock into 71

####packages/apps/Dialer/
* 95ac66c Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/packages/apps/Dialer into 71

####packages/apps/Email/
* ca5e235 Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/packages/apps/Email into 71

####packages/apps/EmergencyInfo/
* 015740d Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/packages/apps/EmergencyInfo into 71

####packages/apps/ExactCalculator/
* 9c17d63 Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/packages/apps/ExactCalculator into 71

####packages/apps/Gallery2/
* eecc8c0 Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/packages/apps/Gallery2 into 71

####packages/apps/KeyChain/
* 9b8fb55 Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/packages/apps/KeyChain into 71

####packages/apps/Launcher3/
* 858ab71 Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/packages/apps/Launcher3 into 71

####packages/apps/ManagedProvisioning/
* 445a2ef Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/packages/apps/ManagedProvisioning into 71

####packages/apps/Messaging/
* acb1b4a Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/packages/apps/Messaging into 71

####packages/apps/Nfc/
* 71cd359 Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/packages/apps/Nfc into 71

####packages/apps/PackageInstaller/
* 92a86b3 Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/packages/apps/PackageInstaller into 71

####packages/apps/PhoneCommon/
* dafee13 Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/packages/apps/PhoneCommon into 71

####packages/apps/Settings/
* 559033e Revert QCOM stuff which links to proprietary APKs

####packages/apps/Stk/
* 4658859 Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/packages/apps/Stk into 71
* 25adf7f Revert "Stk: New launcher icon"

####packages/apps/TV/
* 867cecd Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/packages/apps/TV into 71

####packages/apps/Tag/
* 1d23cbf Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/packages/apps/Tag into 71

####packages/apps/crDroidSettings/
* bed90a7 Merge pull request #3 from beroid/7.0
* 9c14157 crDroid: Update RU translations

####packages/inputmethods/LatinIME/
* 30345ab Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/packages/inputmethods/LatinIME into 71

####packages/providers/BlockedNumberProvider/
* 5efb4ff Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/packages/providers/BlockedNumberProvider into 71

####packages/providers/CalendarProvider/
* 4554466 Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/packages/providers/CalendarProvider into 71

####packages/providers/CallLogProvider/
* c7da1a9 Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/packages/providers/CallLogProvider into 71

####packages/providers/DownloadProvider/
* 90b9ca3 Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/packages/providers/DownloadProvider into 71

####packages/providers/MediaProvider/
* 982c219 Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/packages/providers/MediaProvider into 71

####packages/providers/TelephonyProvider/
* 846e328 Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/packages/providers/TelephonyProvider into 71

####packages/providers/UserDictionaryProvider/
* 831d9a6 Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/packages/providers/UserDictionaryProvider into 71

####packages/screensavers/PhotoTable/
* 35ac4d3 Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/packages/screensavers/PhotoTable into 71

####packages/services/Car/
* 038acd5 Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/packages/services/Car into 71

####packages/services/Mms/
* 0d09a5b Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/packages/services/Mms into 71

####packages/wallpapers/LivePicker/
* 2751676 Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/packages/wallpapers/LivePicker into 71

####system/bt/
* 1a855c2 Revert HFP 1.7 for new impl

####system/core/
* ce7d592 Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/system/core into 71

####system/extras/
* 19661b4 Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/system/extras into 71

####system/keymaster/
* 6455181 Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/system/keymaster into 71

####system/media/
* d7d1992 Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/system/media into 71

####system/netd/
* b081d9a Revert "server: Add custom implementation for tethering and statistics"
* 825101b Revert "netd: Trap dns calls"

####system/security/
* 79f2dc9 Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/system/security into 71

####system/sepolicy/
* 1ced08f Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/system/sepolicy into 71

####system/tools/aidl/
* 87149c8 Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/system/tools/aidl into 71

####system/vold/
* 6c41ce1 Merge tag 'android-7.1.0_r4' of https://android.googlesource.com/platform/system/vold into 71

####CRDroid Android Nougat source changes of 10-25-2016 End.

10-24-2016
====================

####CRDroid Android Nougat source changes of 10-24-2016:

####vendor/cm/
* e724a1c envsetup: Fix cafremote/aospremote for projects with non-standard paths
* 5bf4527 charger: Use the same metrics as recovery to pick a density
* 4cc370e cm: charger: Center capacity and vertical offset

####CRDroid Android Nougat source changes of 10-24-2016 End.

10-23-2016
====================

####Device specific Changes of 10-23-2016 Start:

####Device/Quark/
* 97bbc6e Quark: Fix camera FC when Temporal Noise Reduction is enable

####Device specific Changes of 10-23-2016 End.

***

####CRDroid Android Nougat source changes of 10-23-2016:

####build/
* 2e887b3 Fix a race condition while building the recovery patch (needed for msm8226)

####hardware/invensense/
* 1693470 Merge tag 'android-7.1.0_r4' into HEAD

####packages/apps/DUI/
* 6fcc56c SmartBar: add Flip button animation [1/2]

####packages/apps/Dialer/
* 571bf69 Let InCallUI handle proximity sensor for incoming calls [2/2]

####packages/apps/crDroidSettings/
* 0e07af5 SmartBar: add Flip button animation [2/2]
* c209899 Add Status Bar Ticker [2/2]
* 9dba85e crdroid: Fix battery bar animation
* e44ea19 Merge pull request #2 from beroid/7.0
* 3c31c28 crDroid: Update RU translations
* f33f0c4 Add BatteryBar customizations [2/2]

####vendor/cm/
* ab9ffbc Fix Truphone APN

####CRDroid Android Nougat source changes of 10-23-2016 End.

10-22-2016
====================

####CRDroid Android Nougat source changes of 10-22-2016:

####frameworks/av/
* a38ed90 libcameraservice: Don't pass NULL args on setCallbacks call
* 4d96ff2 Merge f4657152e3b92b6690f4f4e169e5a0efa9be4d99 on remote branch

####frameworks/base/
* 62e6c41 Forward port Samsung STK support (frameworks/base)

####frameworks/opt/telephony/
* c949101 Forward port Samsung STK support (frameworks/opt/telephony)

####packages/apps/crDroidSettings/
* bcb5aef Merge pull request #1 from beroid/7.0
* 3e56eb3 crDroid: RU translations
* fc791b3 crdroid: Add SystemUI Tuner controls

####CRDroid Android Nougat source changes of 10-22-2016 End.

10-21-2016
====================

####CRDroid Android Nougat source changes of 10-21-2016:

####device/qcom/sepolicy/
* c9dda58 sepolicy: per_mgr: Allow services to find peripheral_manager
* ddc9071 Add SELinux support for factory reset protection

####external/DUtils/
* f6f342b DUI: fix SysUI FC when chosing a big img as navbar icon
* 5f18ee1 Add AOSP Keyboard to blacklist
* 96f9c8b DUI: Remove screenrecord [2/2]

####packages/apps/crDroidSettings/
* d00cc4b crDroid: Bring-in working CM status bar options
* 4940e46 crDroid: Signature spoofing [2/2]
* 7ee59ff crDroid: Clean unused Navbar parts
* 423f664 Fling longpress: change available timeouts [2/2]
* dce5a37 ColorPickerPreference: Introduce set default button when attribute is set
* 29a4e53 DUI: Initial N checkin

####packages/services/Telecomm/
* 5566789 Add back phone notification LED settings backend (1/2)

####vendor/cm/
* a3a9a13 Add a new APN to device/sample/etc/apns-full-conf.xml for new mcc/mnc assigned to Truphone

####CRDroid Android Nougat source changes of 10-21-2016 End.

10-20-2016
====================

####Device specific Changes of 10-20-2016 Start:

####Device/Quark/
* ac81ce8 Quark: Boardconfig add boot animation opt

####Vendor/Quark/
* 1ba605c Quark: up iSu app

####Device specific Changes of 10-20-2016 End.

***

####CRDroid Android Nougat source changes of 10-20-2016:

####external/DUtils/
* 108dd32 kill app: blacklist more packages
* 9354df5 Last app action: switch back to stock aosp animation [1/2]

####packages/apps/DUI/
* 9a39465 Fling longpress: change available timeouts [1/2]
* 29a74f6 Last app action: switch back to stock aosp animation [2/2]
* 20c79af Fix wrong NAVBAR_LEFT call so it's ready when needed
* b9e9789 Use crDroid activity locations

####CRDroid Android Nougat source changes of 10-20-2016 End.

10-19-2016
====================

####Device specific Changes of 10-19-2016 Start:

####Device/Quark/
* 3a6ab71 Quark: root add isu.sh support
* 17fa783 Quark: root update init.clean
* 46461ea Quark: Enable compress offload features Depends on kernel changes Signed-off-by: bhb27 <fglfgl27@gmail.com>

####Device specific Changes of 10-19-2016 End.

***

####CRDroid Android Nougat source changes of 10-19-2016:

####build/
* e683369 NDE63U

####frameworks/av/
* 62661dc minijail: Add extended policies for all devices

####frameworks/base/
* e2a5d34 wm: Add support for split screen button behavior
* 720e3ae SystemUI: make long pressing recent switch to last app

####hardware/qcom/wlan-caf/
* 5d68fdb Wifi: Quiet some excessive debug output

####packages/apps/CMParts/
* 2505554 cmparts: Add split screen to button behaviors
* 613dfd6 CMParts: Set correct value for clock take two

####packages/apps/Settings/
* fe48416 Add new importance level for blocking lock screen notifications (2/2)

####vendor/cmsdk/
* e721f8c cmsdk: Add support for split screen button behavior

####CRDroid Android Nougat source changes of 10-19-2016 End.

10-18-2016
====================

####CRDroid Android Nougat source changes of 10-18-2016:

####device/qcom/sepolicy/
* 27b3a87 msm8960: Remove the references to misc_device
* 85e3afd Revert "uncrypt needs to write to the BCB"
* 22ea8db Merge tag 'LA.UM.5.5.r1-00900-8x96.0' of git://codeaurora.org/device/qcom/sepolicy into cm-14.0

####external/lzma/
* f48cbdd Updated LZMA SDK to 16.04 stable

####external/skia/
* ccdff3f Merge tag 'LA.UM.5.5.r1-00900-8x96.0' of git://codeaurora.org/platform/external/skia into cm-14.0

####external/wpa_supplicant_8/
* 9bb144b Merge tag 'LA.UM.5.5.r1-00900-8x96.0' of git://codeaurora.org/platform/external/wpa_supplicant_8 into cm-14.0

####frameworks/av/
* 3dad99f seccomp: Permit getsockopt
* 4d06724 Merge tag 'LA.UM.5.5.r1-00900-8x96.0' of git://codeaurora.org/platform/frameworks/av into cm-14.0

####frameworks/base/
* 2d40bb1 SystemUI: add left and right virtual buttons while typing
* ff94386 Merge tag 'LA.UM.5.5.r1-00900-8x96.0' of git://codeaurora.org/platform/frameworks/base into cm-14.0
* 68a4adf Use custom ADB over wifi property
* b2047f4 Implement expanded desktop feature

####frameworks/native/
* c473bd8 Merge tag 'LA.UM.5.5.r1-00900-8x96.0' of git://codeaurora.org/platform/frameworks/native into cm-14.0

####frameworks/opt/net/wifi/
* bb15217 Merge tag 'LA.UM.5.5.r1-00900-8x96.0' of git://codeaurora.org/platform/frameworks/opt/net/wifi into cm-14.0

####frameworks/opt/telephony/
* ed9b90a Merge tag 'LA.UM.5.5.r1-00900-8x96.0' of git://codeaurora.org/platform/frameworks/opt/telephony into cm-14.0

####hardware/qcom/bt-caf/
* 196966a Remove QCOM platform check from top makefile
* a0d21ed libbt: Fix case where SoC type is not set
* 2982599 libbt-qcom: Allow building without proprietary bits
* 59c755c bt-caf: Add guard makefile

####hardware/qcom/wlan-caf/
* a2dc34d Merge tag 'LA.UM.5.5.r1-00900-8x96.0' of git://codeaurora.org/platform/hardware/qcom/wlan into cm-14.0

####libcore/
* 70ef6d8 Merge tag 'LA.UM.5.5.r1-00900-8x96.0' of git://codeaurora.org/platform/libcore into cm-14.0

####packages/apps/Bluetooth/
* e93c758 Merge tag 'LA.UM.5.5.r1-00900-8x96.0' of git://codeaurora.org/platform/packages/apps/Bluetooth into cm-14.0

####packages/apps/CMParts/
* e3f2cd8 CMParts: statusbar: Correct clock style default value
* 5282a35 CMParts: widget: Add WallOfText and Divider preferences
* 71981e9 CMParts: applications: Add Expanded Desktop settings

####packages/apps/CarrierConfig/
* b8c59bf Merge tag 'LA.UM.5.5.r1-00900-8x96.0' of git://codeaurora.org/platform/packages/apps/CarrierConfig into cm-14.0

####packages/apps/CellBroadcastReceiver/
* 4f0c283 Merge tag 'LA.UM.5.5.r1-00900-8x96.0' of git://codeaurora.org/platform/packages/apps/CellBroadcastReceiver into cm-14.0

####packages/apps/Contacts/
* 4700d94 Merge tag 'LA.UM.5.5.r1-00900-8x96.0' of git://codeaurora.org/platform/packages/apps/Contacts into cm-14.0

####packages/apps/ContactsCommon/
* c67a5ec Merge tag 'LA.UM.5.5.r1-00900-8x96.0' of git://codeaurora.org/platform/packages/apps/ContactsCommon into cm-14.0

####packages/apps/DeskClock/
* a6f63bf Merge tag 'LA.UM.5.5.r1-00900-8x96.0' of git://codeaurora.org/platform/packages/apps/DeskClock into cm-14.0

####packages/apps/Dialer/
* 26159fb dialer: Remove proprietary SmartDial extension
* 3ff0622 Merge tag 'LA.UM.5.5.r1-00900-8x96.0' of git://codeaurora.org/platform/packages/apps/Dialer into cm-14.0
* 05c26ee Give speed dial entry editor a sane layout.

####packages/apps/Email/
* 44e40d2 Merge tag 'LA.UM.5.5.r1-00900-8x96.0' of git://codeaurora.org/platform/packages/apps/Email into cm-14.0

####packages/apps/ExactCalculator/
* de1be37 Merge tag 'LA.UM.5.5.r1-00900-8x96.0' of git://codeaurora.org/platform/packages/apps/ExactCalculator into cm-14.0

####packages/apps/Exchange/
* 6bbe564 Merge tag 'LA.UM.5.5.r1-00900-8x96.0' of git://codeaurora.org/platform/packages/apps/Exchange into cm-14.0

####packages/apps/Settings/
* 1066318 Settings: display: Fix accidental build breakage
* 21ffa1c Settings: Implement ADB notification and ADB over network
* 839427b Settings: display: Add expanded desktop preference

####packages/apps/Stk/
* 9d3f066 Merge tag 'LA.UM.5.5.r1-00900-8x96.0' of git://codeaurora.org/platform/packages/apps/Stk into cm-14.0

####packages/apps/UnifiedEmail/
* b6fb810 Merge tag 'LA.UM.5.5.r1-00900-8x96.0' of git://codeaurora.org/platform/packages/apps/UnifiedEmail into cm-14.0

####packages/apps/crDroidSettings/
* a994fcf crdroid: Hide expanded desktop preference

####packages/providers/ContactsProvider/
* 3d435af Merge tag 'LA.UM.5.5.r1-00900-8x96.0' of git://codeaurora.org/platform/packages/providers/ContactsProvider into cm-14.0

####packages/services/Telecomm/
* 14ebde1 Merge tag 'LA.UM.5.5.r1-00900-8x96.0' of git://codeaurora.org/platform/packages/services/Telecomm into cm-14.0

####packages/services/Telephony/
* c2ae960 Merge tag 'LA.UM.5.5.r1-00900-8x96.0' of git://codeaurora.org/platform/packages/services/Telephony into cm-14.0

####system/bt/
* 49bae4d Merge tag 'LA.UM.5.5.r1-00900-8x96.0' of git://codeaurora.org/platform/system/bt into cm-14.0

####system/core/
* 1dbd176 Merge tag 'LA.UM.5.5.r1-00900-8x96.0' of git://codeaurora.org/platform/system/core into cm-14.0

####system/netd/
* 801fe7c Merge tag 'LA.UM.5.5.r1-00900-8x96.0' of git://codeaurora.org/platform/system/netd into cm-14.0

####vendor/cmsdk/
* 26977b4 cmsdk: Refactor Parts to use RemotePreference
* 3805419 cmsdk: RemotePreference API
* 0dae635 cmsdk: Helper for working with Settings URIs
* 78079ea cmsdk: Add support for more preference constraints

####vendor/qcom/opensource/bluetooth/
* e5448ac Merge tag 'LA.UM.5.5.r1-00900-8x96.0' of git://codeaurora.org/platform/vendor/qcom-opensource/bluetooth into cm-14.0

####CRDroid Android Nougat source changes of 10-18-2016 End.

10-17-2016
====================

####CRDroid Android Nougat source changes of 10-17-2016:

####android/
* fe7426b Fork repositories needed for CM translations
* 6566f12 Cleanup the manifest
* e953c2e Remove intel edison from main manifest.

####art/
* b6aa2d7 ART: Add scorpion to the known cpu variants list

####bionic/
* 0d0b7a9 linker: load shims prior to dt_needed check

####device/qcom/sepolicy/
* f5cc43b Promotion of sepolicy.lnx.2.0-00041.
* c0fdfe1 Merge "sepolicy : add selable for "proc/device-tree/cpus""

####frameworks/base/
* 1d475ba SystemUI: fix navbar drawing glitch

####frameworks/native/
* a93dbeb Revert "Revert "input: Adjust priority""

####packages/apps/Bluetooth/
* 73f1cec Bluetooth: Move & improve caf strings
* eec9e74 [2/3]Bluetooth: add "Accept all files" option for incoming files

####packages/apps/CMParts/
* 92b090e cmparts: Replace remaining observers with Observatory
* 69144e9 cmparts: Refactor for RemotePreference and SettingsHelper

####packages/apps/CellBroadcastReceiver/
* c772391 Themes: Expose hardcoded styles and colors for themes
* e39ce5f Hide CMAS dev options in user builds

####packages/apps/Messaging/
* 06c98cd Messaging: make some more elements use accent instead of primary
* 6f61484 Messaging: show snackbar instead of toast when deleting conversation
* d91a847 Messaging: Switch to mipmap launcher icons
* 6075066 MediaPicker: Check for NPE
* f9e627a Messaging: fix bad recycle on sending two mms in a row
* 3fcc9ef Use app settings for conversation settings if no custom set
* 739c76c Messaging app crashes after a few MMS
* 5b14156 Fixed storage permission issue for attachments Moved some audio library tab related string to cm_strings.xml
* 2e6e88f Added support for video and audio mms attachments
* 0011a89 Add UI/UX capability to attach a saved video to a MMS message
* d4f36c2 Play an audible notification on receiving a class zero message. Changes ported from http://review.cyanogenmod.org/#/c/125457/
* 6875156 Messaging: Implement saved video attachments in MMS
* d2f0329 Messaging: bring back accent color
* f423d7a Messaging App is crashing when storage  memory is full
* 0f9830d Fix menu item highlight color.
* 11642e0 Improve swipe to delete strings
* 116e328 Messaging: Toggable keyboard emoticons access
* a00ab15 Messaging: Swipe right to delete conversation
* defe1da MessageQueue: Process pending messages per subscription
* 6ac4bdf Messaging: change Avatar fontFamily to sans-serif-medium
* 76fd9c1 Messaging: Implement option for swipe to delete.

####packages/apps/Settings/
* 7f815e9 settings: Add a RemotePreference for device-specific doze settings
* 298feb2 settings: Simplify RemoteSummaryProvider for new API

####vendor/cmsdk/
* 32921b7 cmsdk: Fix lint warning in string conversion

####CRDroid Android Nougat source changes of 10-17-2016 End.

10-16-2016
====================

####CRDroid Android Nougat source changes of 10-16-2016:

####frameworks/base/
* a95ee9f PowerManager: Add proximity check on wake

####packages/apps/AudioFX/
* 98931b9 AudioFX: fix missing virtualizer

####packages/apps/CMParts/
* 754340c CMParts: statusbar: Set default preference values in XML
* 443b304 CMParts: weather: Correct the default unit for each Locale

####packages/apps/DeskClock/
* f1d91c1 Make new menu entry to link to cLock widget settings.

####packages/apps/Settings/
* 695ef5f settings: Remove lock screen blur stuff breaking build

####packages/apps/crDroidSettings/
* 099999a crdroid: Revamp quick settings strings and layout
* 2765cc7 Custom QS rows/columns [2/2]
* cd297a6 Custom small QS tiles [2/2]
* 85532c7 crdroid: Remove app sidebar for now
* a4886ef crdroid: Fix persistence in App Sidebar

####packages/inputmethods/LatinIME/
* 8832d47 LatinIME: Add shortcuts support

####system/core/
* 6b71e30 init: Add support for kernels that don't have finit_module

####CRDroid Android Nougat source changes of 10-16-2016 End.

10-15-2016
====================

####CRDroid Android Nougat source changes of 10-15-2016:

####bionic/
* 938781e Revert "bionic: Allow devices to add device specfic static libs"

####bootable/recovery/
* f4f6705 updater: Allow devices to suppress BLKDISCARD
* c07204f sr: Add performance control

####external/icu/
* 7b4f34b icu: Regenerate ICU data

####frameworks/base/
* cac7ffc BluetoothAdapter: disable logspew

####frameworks/native/
* a58a9e0 Revert "libgui: Provide M-compatible sensors ABI"

####packages/apps/CMParts/
* 0e6cfa0 cmparts: Cleanup on aisle 9

####packages/apps/Eleven/
* dfad377 Eleven: Simplify MediaSession queue processing

####packages/apps/crDroidSettings/
* 1ca7589 crdroid: Rework and move things around

####CRDroid Android Nougat source changes of 10-15-2016 End.

10-14-2016
====================

####CRDroid Android Nougat source changes of 10-14-2016:

####device/qcom/sepolicy/
* 838bb12 Merge "sepolicy: allow dataservices to set system property"
* ea014a6 sepolicy : add selable for "proc/device-tree/cpus"
* 8c11b4a Merge "file_contexts: Adding context to block devices"
* 9ff8c96 sepolicy: allow dataservices to set system property
* 5eee01d Merge "sepolicy: Update security policy for audioserver"

####frameworks/av/
* f465715 Promotion of av-aosp.lnx.2.0-00013.
* 071fee6 Merge "MediaPlayerService: allow next player to be NULL" into av-aosp.lnx.2.0-dev
* 129e357 Merge "MediaPlayerService: avoid invalid static cast" into av-aosp.lnx.2.0-dev
* 1606558 Merge "Fix build breakage caused by commit 940829f69b52d6038db66a9c727534636ecc456d." into av-aosp.lnx.2.0-dev
* e358ade Merge "SoftMPEG4: Check the buffer size before writing the reference frame." into av-aosp.lnx.2.0-dev
* eeaefdd Merge "better validation lengths of strings in ID3 tags" into av-aosp.lnx.2.0-dev
* bbb649b Merge "Add EFFECT_CMD_SET_PARAM parameter checking" into av-aosp.lnx.2.0-dev
* a3896c5 Merge "soundtrigger: add size check on sound model and recogntion data" into av-aosp.lnx.2.0-dev
* 7c49720 Merge "Revert "audioflinger: don't call flush/resume if track is removed"" into av-aosp.lnx.2.0-dev

####frameworks/base/
* 095f9ea SystemUI: Use Tuner API for CM settings
* d0adc72 systemui: Tweak the media queue UX
* 84b06b5 SystemUI: tuner: Allow Tuner API for System settings

####packages/apps/Bluetooth/
* d2f3fdc bluetooth: Disable logspam from GattService
* 3375584 Kill logspam during battery level events
* 446714d bluetooth: Tone down the logspam

####packages/apps/CMParts/
* 0770323 CMParts: weather: Make 'Add weather provider' button more obvious

####packages/apps/crDroidSettings/
* 1a17067 Add App sidebar [2/2]

####CRDroid Android Nougat source changes of 10-14-2016 End.

10-13-2016
====================

####CRDroid Android Nougat source changes of 10-13-2016:

####build/
* 7ec1d2d NDE63T
* e228280 Clean up vendor image handling - DO NOT MERGE
* 6e7e185 NDE63S

####device/qcom/sepolicy/
* 6a0cbaf file_contexts: Adding context to block devices
* 35c14e1 sepolicy: Update security policy for audioserver
* 9a91d34 Merge "sepolicy: allow mmi access kmsg"

####external/sl4a/
* f50992a [DO NOT MERGE ANYWHERE] Add functions for explicit control VT Settings

####frameworks/av/
* 8f2f779 libstagefright: Support YVU420SemiPlanar camera format

####frameworks/base/
* 71490dc Revert "Add support for sending raw commands"
* 821f8fe SystemUI: make sure to expand all the way when flinging
* 4746e9c Do not scan a file which cannot be read
* 4608a60 Should use scan flag, or it will not scan device.
* 71c3a63 MediaScanner: Detect folders
* 6101526 Add support for sending raw commands
* 866b194 Properly handle null URIs.
* 58cc1bd MiniThumbFile: Fix image/bitmap retrieval
* 0fed1d8 Rework thumbnail handling
* 8984d33 mountservice: Don't nuke all volumes when decrypting
* 003cfca mountservice: Shut down volumes before restarting framework
* 577e72f MountService: ensure VolumeRecord with UUID exists before modifying
* e1a3d42 perf: Add missing activity resumed trigger
* c7758fb Revert "SystemUI: tuner: Fix up button navigation in activity"
* 9a61895 Ignore loss of IPv6 provisioning when not avoiding bad Wi-Fi.
* 03d0f46 Slightly simplify IpManager#compareProvisioning.
* a205569 Conditionally accept loss of on-link IPv6 DNS servers
* cadd8e9 Refactor "avoid bad wifi" logic into a utility class
* 2d22d81 Continue if package is not in system
* 7078020 Rematch wifi networks when the avoid bad wifi setting changes.
* e6fb776 Add debug output for bad wifi avoidance restrictions.
* a21d687 Support "don't ask again" in the avoid bad wifi dialog.
* 964c76b Update the avoid bad wifi settings on the handler thread.
* 4110093 Disable network switching toasts on Verizon.
* 18fce9a Unit tests for avoid bad wifi networks setting.
* 6123f6d Support displaying a dialog when wifi becomes unvalidated.
* 1bfa4c5 Support ignoring penalty for bad wifi networks
* ce5bc7f Explicitly pass old score to updateCapabilities
* 8d4ca48 Change bang to x for indication of no internet
* 874ec8c Fixed a bug with incorrect handling of onUnlockUser

####frameworks/opt/telephony/
* ce344a7 Add stub of avoidUnvalidated() to ConnectivityServiceMock.
* c889225 Dispose pendingMO connection on phone type switch.

####packages/apps/Bluetooth/
* 2d03e3e Change MAP to send one new message event when encrypted storage is unlocked

####packages/apps/CMParts/
* ee95498 CMParts: weather: Actually mark selected provider as active
* 01fc9e6 cmparts: Overhaul the performance and power setttings

####packages/apps/CMWallpapers/
* a80f662 cmwalls: Clear lockscreen wallpaper too

####packages/apps/Settings/
* 8dec027 Settings: Add toggles for several CM additions
* 20af3c2 settings: Implement SummaryProvider for external tiles
* e71061a Settings: battery: Add CMParts perf profiles preference
* da8f345 Import translations. DO NOT MERGE
* 8caf412 Update text of wifi to cell autoswitch toggle
* be29a83 Import translations. DO NOT MERGE
* e2759d1 Import translations. DO NOT MERGE
* 7099cf4 Import translations. DO NOT MERGE
* b5f4595 Import translations. DO NOT MERGE
* 93e2917 Add a "Don't ask again" checkbox to the avoid bad wifi dialog.
* a8a9c10 Import translations. DO NOT MERGE
* e473aea Bad Wi-Fi: Change strings to carrier specs
* 3cedf83 Add a "Cellular data fallback" pref.
* 1be3441 Fix unintended modification of the NO_INTERNET dialog.
* 5f88ee9 Support displaying a dialog when Wi-Fi loses Internet access.

####packages/apps/WallpaperPicker/
* 8164b5c Update the WallpaperPicker

####packages/services/Telephony/
* 45e0fc2 Cleanup Connections in conference controllers on CDMA<-->GSM change.

####system/core/
* dfca6cd Use BOARD_USES_VENDORIMAGE to detect vendor image presence - DO NOT MERGE

####vendor/cm/
* df96b44 cm: Re-add WallpaperPicker
* 2e994ce Update to smali/baksmali v2.2b3
* 763438b cm: changelog: Update changelog for 13.0 releases
* e6ba745 cm: config: Build telephony-ext for all devices

####vendor/cmsdk/
* 5d787c2 cmsdk: preference: Add SecureSettingSwitchPreference
* f4cd277 cmsdk: Update performance profile descriptions

####CRDroid Android Nougat source changes of 10-13-2016 End.

10-12-2016
====================

####Device specific Changes of 10-12-2016 Start:

####Device/Quark/
* 83736ab Quark: root cleanup improve clean-devices and add iSu reboot service support
* 4ad01fd Quark: Overlay cmsdk disable proximityCheckOnWake Not need anymore
* 0e5c255 Quark: overlay Update Power_profile

####Vendor/Quark/
* 17765d6 Quark: Up iSu v 1.2

####Device specific Changes of 10-12-2016 End.

***

####CRDroid Android Nougat source changes of 10-12-2016:

####build/
* 92b2fac NDE63R
* ea5d153 Updating security string to 2016-11-05 on nyc-dev
* 560ccb0 Updating Security String to 2016-11-01 on nyc-dev
* 1dfff40 NDF12
* 87acc1c merge in nyc-dr1-release history after reset to nyc-dr1-dev

####device/qcom/sepolicy/
* 3fd77be Merge "common: Add policy for bluetooth on FFBM"
* d2f7561 sepolicy : move coresight_prop to  core_property_type
* 49b68dc common: Add policy for bluetooth on FFBM

####external/chromium-webview/
* 9c7ae2b resolve merge conflicts of e9d901a to nyc-dev

####external/conscrypt/
* 68a82f6 Fix typo in name of des-ede mapping

####external/expat/
* 5b5f716 Fix cast from pointer to integer of different size
* f74f2bf Security Vulnerability - CVE-2012-6702 and CVE-2016-5300

####external/libavc/
* 8577253 Decoder: Fixes for handling errors in multi-slice MB Aff streams
* 8aba266 Fix in the case of invalid SPS PPS

####external/sl4a/
* bdc96fa merge in nyc-dr1-release history after reset to nyc-dr1-dev

####external/uicommon/
* 97fe017 uicommon: Fix StopMotionVectorDrawable for N

####frameworks/av/
* a088de6 Limit mp4 atom size to something reasonable
* bf6f3aa SampleIterator: clear members on seekTo error
* efbe57e Check mprotect result
* a0555f5 IOMX: do not clear buffer if it's allocated by component
* 7352b65 OMXNodeInstance: sanity check portIndex.
* 6e5985f IOMX: allow configuration after going to loaded state
* 945bac9 Fix free-after-use for MediaHTTP
* 9deaa27 IOMX: do not convert ANWB to gralloc source in emptyBuffer
* 8947e99 Radio: get service by value.
* 7eae5b2 SoundTrigger: get service by value.
* 58ef1e9 Fix stack content leak vulnerability in mediaserver
* 11a565b Fix potential overflow in Visualizer effect
* c958a18 DO NOT MERGE: IOMX: work against metadata buffer spoofing

####frameworks/base/
* 48ce97a Avoid crashing when downloading MitM'd PAC that is too big am: 7d2198b586 am: 9c1cb7a273 am: 6634e90ad7 am: 66ee2296a9
* ad58c1c DO NOT MERGE Check caller for sending media key to global priority session
* d206d52 Fix build break due to automerge of 7d2198b5
* c186ac5 Catch all exceptions when parsing IME meta data
* a4a346b Fix deadlock in AcitivityManagerService.
* 7b79e69 Only return password for account session flow if the caller is signed with system key and have get_password permission.
* 6be1713 Ensure munmap matches mmap
* cac4e4e Fix setPairingConfirmation permissions issue (2/2)
* 420ccbf DO NOT MERGE) ExifInterface: Make saveAttributes throw an exception before change
* 9c20939 Backport changes to whitelist sockets opened by the zygote.
* e5387e1 DO NOT MERGE Stop work challenge freeform bypass
* e058709 Merge "Use "all_downloads" instead of "my_downloads"." into nyc-dr1-release
* 93ce43f merge in nyc-dr1-release history after reset to nyc-dr1-dev
* 5756cb0 Use "all_downloads" instead of "my_downloads".

####frameworks/opt/telephony/
* 100a918 merge in nyc-dr1-release history after reset to nyc-dr1-dev

####hardware/qcom/audio/default/
* 6eca75d Fix potential overflow in Visualizer effect

####packages/apps/Bluetooth/
* a3a09d2 Fix setPairingConfirmation permissions issue (1/2)

####packages/apps/CMParts/
* be40850 CMParts: Add performance profile settings
* 63d9c6d cmparts: Implement summaries for dashboard tiles

####packages/apps/Launcher3/
* c2b630c Preventing a shortcut which requires permissions from being added to homescreen

####packages/apps/Settings/
* d7e9186 merge in nyc-dr1-release history after reset to nyc-dr1-dev

####packages/apps/crDroidSettings/
* 5540073 crdroid: Clean up recent settings
* 4e34496 Immersive Recents [2/2]
* de9a2b3 Add ability to permanently hide apps from recents [2/3]
* 06d4906 Customizable lockscreen shortcuts [2/2]

####packages/providers/DownloadProvider/
* ceec8c3 Enforce calling identity before clearing.

####packages/services/Telephony/
* f8341dc merge in nyc-dr1-release history after reset to nyc-dr1-dev

####system/core/
* 0982640 liblog: add __android_log_close()
* 9e62f74 merge in nyc-dr1-release history after reset to nyc-dr1-dev

####system/media/
* c098dd1 Fix potential overflow in Visualizer effect

####system/sepolicy/
* 6b1268f Allow the zygote to stat all files it opens.

####vendor/cmsdk/
* cd98e0b cmsdk: Rework the PerformanceManager

####CRDroid Android Nougat source changes of 10-12-2016 End.

10-11-2016
====================

####CRDroid Android Nougat source changes of 10-11-2016:

####build/
* 58d48ba NDE63Q

####frameworks/base/
* 7c2361f SystemUI: System UI force close when switch font size

####packages/apps/CMParts/
* 1827c85 cmparts: Implement SummaryProvider for a few components
* ee8f6e8 cmparts: Add PartsRefresher for updating remote UI components
* 3b9691d cmparts: Weather service settings

####packages/apps/DUI/
* 393bd9f DUI: Initial N checkin

####packages/apps/Dialer/
* 5e6eca1 Merge "Dialer: fix the runtime exception issue for smartsearch."
* d944ea7 Merge "IMS-VT: InCallUI fragment cropped in landscape"
* 29bd7a3 Merge "IMS-VT: FR36492 - UI to disable picture in picture mode"
* 3da0a47 Merge "IMS-VT: Handle configuration changes on low battery Video call"
* 53ec937 IMS-VT: Handle configuration changes on low battery Video call
* 6403294 IMS-VT: FR36492 - UI to disable picture in picture mode
* 1cc84c2 IMS-VT: InCallUI fragment cropped in landscape
* d9bad58 IMS-VT: Fix preview size issue during VT call
* 412ad2c Dialer: fix the runtime exception issue for smartsearch.

####packages/apps/Settings/
* 9d1a4fb settings: Add permissions for CMParts

####packages/apps/crDroidSettings/
* ba6c413 settings: less notifications sound (2/2)
* c5ee33d Add configurable expanded desktop settings [2/2]
* c24b607 Add option to hide lockscreen clock, date & alarm text [2/2]

####packages/services/Telecomm/
* 509f1b4 Emergency Call when there is no room left for new Call.

####vendor/cm/
* e3ed12c Gello artifact v40

####vendor/cmsdk/
* 7928707 cmsdk: Update API
* c27e31f cmsdk: Add support for PartsRefresher to CMPartsPreference

####CRDroid Android Nougat source changes of 10-11-2016 End.

10-10-2016
====================

####CRDroid Android Nougat source changes of 10-10-2016:

####device/qcom/sepolicy/
* 33634b6 Merge d22eecffecc4bc284dd053b01181c854e3a0df2a on remote branch
* f7a12e8 Sepolicy: Allow mediaserver to access media_settings_xml_prop
* 47ef8dd Sepolicy: Allow mediaserver/mediacodec to access media.msm8956hw

####external/wpa_supplicant_8/
* 9b65a6b Merge 4b90e06ec3e20955d327a9da9e806b2591967b00 on remote branch

####frameworks/av/
* ae15d99 Merge commit 'a58cbdf8b5f132301ff0bc7b9144c1dade76ffc0' into remote

####frameworks/base/
* 596c1da Lockscreen: Introduce window type TYPE_KEYGUARD_PANEL
* 51ba7c5 Merge commit '77024009f446b1579a181591d642d42ec50c6213' into remote

####frameworks/native/
* be0d6af Rename dump methods to dumpState (again)
* 5950f0c Merge 6ab69f0ef7f3adb6be11291bab3cffb78ba2e92a on remote branch

####frameworks/opt/net/wifi/
* 3af8543 Merge 8d36019a03d68dfba436532d105e1d233217bcc2 on remote branch

####frameworks/opt/telephony/
* a4dec37 Merge 0145c06bae969f95bf54df9f798a945ed506096b on remote branch

####hardware/qcom/bt-caf/
* 748dc15 Merge 98a63b9f6db239735a2057a03848bfc57962ba13 on remote branch

####hardware/qcom/wlan-caf/
* c461d90 Merge 6d1aa565b893b707a59f5c91d0d4438b69fdbf62 on remote branch

####packages/apps/Bluetooth/
* 0611b4c Merge 2cc1cf4eb2f53741d072fe2f26401aab86d1965f on remote branch

####packages/apps/CMParts/
* b63cd66 Fix fragment launching
* 4f34349 Fix reaching PrivacySettings menu

####packages/apps/CellBroadcastReceiver/
* 5bd2986 Merge 00525d31d18aa3adff5f229eac2f6de8c71e130f on remote branch

####packages/apps/Contacts/
* 5bede15 Merge 64df2d11762aef48ef6cb62fb244937bee6fd1d5 on remote branch

####packages/apps/ContactsCommon/
* 2c45694 Merge a9ffae166483e95f4f71f0ec5fddb955eeb81357 on remote branch

####packages/apps/DeskClock/
* 58bbc86 Merge 34f9de6c71ea9956a1336238522179de1cd0bd19 on remote branch

####packages/apps/Dialer/
* 5051b2c Merge 0ecb265c960cac127559d0c69776a3fcef6f56e2 on remote branch

####packages/apps/Email/
* c3323be Merge f7fe6872d5a349a8458331d93aa217cb59f1e004 on remote branch

####packages/apps/Exchange/
* c9feb64 Merge 9e2d7c47751ac34310c493443dea58ae65863406 on remote branch

####packages/apps/Nfc/
* 3982619 Nfc: read extra properties of Mifare Classic

####packages/apps/Stk/
* a161298 Merge aff944dfed0e5d64043d5304a41d751e34ba802a on remote branch

####packages/apps/UnifiedEmail/
* 8c443fa Merge 72eb5ae0c0ea8a8dd112b7c017a81e537d4dfaca on remote branch

####packages/apps/crDroidSettings/
* 49ac75b crdroid: Improvise crdroid logo string
* aedf216 Rework crDroid logo [2/2]
* c74318e crdroid: Initial adaptation of margaritov colorpicker

####packages/providers/ContactsProvider/
* ff88e5f Merge ebc440123b003483b058c44b1e5fea4fa43fc2e1 on remote branch

####packages/services/Telephony/
* 166f9bb Merge d4bfdc2a548343a852d9c315a989f4e4fe9fb8ed on remote branch

####system/bt/
* d8afca9 Merge f3be84555a575f8ab6089a54df927364231972e3 on remote branch

####system/core/
* 68f850f Merge ca7fdffa38cd7c6114e3d82c7f9e1b02433e91e4 on remote branch

####CRDroid Android Nougat source changes of 10-10-2016 End.

10-09-2016
====================

####CRDroid Android Nougat source changes of 10-09-2016:

####android/
* 169d4bd Use cm android_system_tools_aidl
* 6477b08 cm: Update to android-7.0.0_r14

####build/
* 79c171a ninja: increase maximum suffix length

####external/DUtils/
* 60a8c46 Intial modifications for N bringup

####frameworks/av/
* 135af12 mediaserver: Fix LOCAL_CFLAGS
* aa07766 stagefright: omx: Don't signal dataspace change on legacy QCOM

####frameworks/base/
* cbefcdf input: Add option to toggle pointer icon when using stylus
* 8dbb414 GlobalActions: Use circular user avatars
* 81e4d9f Move high touch sensitivity and hovering to InputService
* c53d6b1 statusbar: fix overlapping backgrounds when expanded
* c5e0329 Keyguard: Get your weather on... the lock screen [1/3]
* cf97b6b Add Weather Content Provider [5/5]

####packages/apps/CMParts/
* e0bc724 CMParts: Update contributors cloud DB
* 73acb44 cmparts: Reposition a few dashboard items
* ba2fa52 cmparts: Search improvements

####packages/apps/LockClock/
* b6674c2 lockclock: Use protected broadcasts when talking to SystemUI

####packages/apps/Settings/
* 7e3c0e9 settings: Add link to Weather settings in CMParts
* 8d3f7e4 Keyguard: Get your weather on... the lock screen [3/3]

####packages/apps/crDroidSettings/
* 62d110b crdroid: Maintain consistency for toggle strings
* 186682a crdroid: Fix easy toggles [2/2]
* 0ea0f13 Data tile: make it customizable by the user [2/2]
* f1d73f2 crDroid logo in statusbar (2/2)
* fc780fb Add support to disable immersive messages [2/2]
* 93ce3e1 Add support for force expanded notifications [2/2]
* 2f1488e crdroid: Add Notifications category
* 5a03d6d Add BT easy toggle [2/2]
* 4dd24c1 Add WiFi easy toggle [2/2]

####packages/providers/WeatherProvider/
* a4ec0a0 weatherprovider: Make direct-boot aware

####packages/services/WeatherService/
* 15c3bd4 weatherservice: Update target SDK

####vendor/cm/
* ae07227 sepolicy: Allow apps to find the weather service

####vendor/cmsdk/
* 33fc2d4 cmsdk: Migrate STYLUS_ICON_ENABLED to CMSettings
* a9367b4 cmsdk: Remove duplicate legacy system element
* 152ef22 Merge branch 'cm-13.0' of git://github.com/CyanogenMod/cm_platform_sdk into cm-14.0
* 0cee14b cmsdk: Start Weather service in onUnlockUser
* 08086df cmsdk: Add constraints support for CMHardware features

####CRDroid Android Nougat source changes of 10-09-2016 End.

10-08-2016
====================

####CRDroid Android Nougat source changes of 10-08-2016:

####build/
* c2064fe Add LOCAL_AIDL_FLAGS

####device/qcom/sepolicy/
* 626feae Merge "sepolicy: Allow diag access for RIDL/LogKit II"

####frameworks/base/
* 5fb1cb7 SystemUI: Enable three icon switching within QS DND tile

####packages/apps/CMParts/
* 442fe83 CMParts: Notification light: Fix for app customization
* 165ebdf cmparts: Make CMParts searchable
* 974a0ff cmparts: Change how parts are launched

####packages/apps/Eleven/
* 0df7f25 Eleven: Correctly set shake to play

####packages/apps/Settings/
* a771c0e settings: Correctly index SwitchPreferences
* 9b52544 Settings: Fix possible NPE
* 23e795c Settings: add package name to app info
* 71d15cf Revert "Settings: Display percentage power"

####packages/apps/crDroidSettings/
* 8baa7e7 Add Haptic Feedback to QS tiles [2/2]
* 32fa255 crdroid: Fix Seek Bar Preference usage
* ee56ace crdroid: launch default music player on headset connect [1/2]

####packages/services/CMAudioService/
* 2f89384 cmaudioservice: Make direct boot aware

####system/tools/aidl/
* 5a7cbce AIDL: Add option to generate No-Op methods
* 6d7e0fa aidl: Support for duplicate methods having different arguments

####vendor/cmsdk/
* 009662e cmsdk: Re-enable use of custom AIDL generation
* 0452eba cmsdk: Add search resources plumbing for CMParts
* 5ba4845 cmsdk: Change how parts are launched

####CRDroid Android Nougat source changes of 10-08-2016 End.

10-07-2016
====================

####Device specific Changes of 10-07-2016 Start:

####Device/Quark/
* 538a9a4 cmactions: set wakelock based on screen state
* e993cd5 cmactions: Hold a wakelock when the screen is on
* 264390e Quark: Remove writes to IPv6 router advertisements

####Vendor/Quark/
* 3f9973e Quark:  shamu: change certificate to presigned on apps that are in playstore

####Device specific Changes of 10-07-2016 End.

***

####CRDroid Android Nougat source changes of 10-07-2016:

####android/
* 4e462bf Use clone-depth="1" for all pre-built projects.

####device/qcom/sepolicy/
* 424b4c7 sepolicy: allow qvrd access to sensors

####frameworks/base/
* 12d7667 SystemUI: statusbar: Fix status bar brightness control feature
* 8398430 Revert "SystemUI: Add support for charging animation"

####packages/apps/CMParts/
* 593f29b CMParts: statusbar: Add double-tap to sleep switch
* a4e6442 CMParts: Navigate back only when up button is enabled

####packages/apps/Stk/
* f7f4409 Stk: New launcher icon

####packages/apps/crDroidSettings/
* 5ce4e8a crdroid: Clean up Misc Settings
* 013c00c crdroid: Hide settings which are not ready

####system/bt/
* ade8220 bt: Add wiimote pairing support

####vendor/cmsdk/
* c4f27d5 Themes: Introduce theme mixes into ThemesContract

####CRDroid Android Nougat source changes of 10-07-2016 End.

10-06-2016
====================

####Device specific Changes of 10-06-2016 Start:

####Vendor/Quark/
* f750099 Quark: add iSu apk

####Device specific Changes of 10-06-2016 End.

***

####CRDroid Android Nougat source changes of 10-06-2016:

####build/
* dc72bda NDE63P

####device/qcom/sepolicy/
* 9fdb145 sepolicy: Allow diag access for RIDL/LogKit II

####frameworks/av/
* 7566651 MediaPlayerService: allow next player to be NULL
* c4a2be2 MediaPlayerService: avoid invalid static cast
* deef247 Fix build breakage caused by commit 940829f69b52d6038db66a9c727534636ecc456d.
* c8d25ba SoftMPEG4: Check the buffer size before writing the reference frame.
* 098e43c better validation lengths of strings in ID3 tags
* 4a8fe81 Add EFFECT_CMD_SET_PARAM parameter checking
* 841f610 soundtrigger: add size check on sound model and recogntion data
* eae5335 Revert "mediacodec: minijail: Enable exporting of policy files"
* 25de41f libstagefright: Add support for NV21 color format
* a58cbdf Promotion of av-aosp.lnx.2.0-00011.

####frameworks/base/
* 437f0fc SystemUI: statusbar: Fix QS quick pulldown feature
* 3ea7047 SystemUI: tuner: Fix up button navigation in activity
* fa3846b SystemUI: attach a queue to media player notifications

####frameworks/native/
* 4a070c5 Conditionally revert "HWC2: Don't set null handle for client layers"

####packages/apps/CMParts/
* 45d2327 CMParts: statusbar: Set summary for clock AM/PM style

####packages/apps/Dialer/
* fbe31ac Re-add dialer lookup.

####packages/apps/Eleven/
* 609ca18 eleven: Add support for the MediaSession queue

####packages/apps/Settings/
* 3b8f4d9 Update text of wifi to cell autoswitch toggle
* efecdc2 Settings: remove double press power for camera from Display

####packages/apps/crDroidSettings/
* c4830f6 Ability to hide superuser status bar icon [2/2]
* e4adc9d crdroid: Add lockscreen features [3/3]
* 4516a3d Remove dashboard tile summaries [3/3]
* 385b2f1  Live Volume Steps [2/2]
* e2ae333 crdroid: Add Sound category
* 520136a crdroid: Disable/Enable screenshot sound [2/2]

####system/vold/
* 024a285 vold: Fix build warning

####vendor/cm/
* d303031 extract_utils: Do not change app SRC if there are arguments

####CRDroid Android Nougat source changes of 10-06-2016 End.

10-05-2016
====================

####CRDroid Android Nougat source changes of 10-05-2016:

####build/
* b96dd5c We want Browser
* 96c2103 Show complete command with args when ComputePatch fails

####device/qcom/common/
* d953db5 common: Add extraction scripts for common qcom blobs

####device/qcom/sepolicy/
* d22eecf Promotion of sepolicy.lnx.2.0-00040.

####external/ffmpeg/
* 9e7e1db ffmpeg: Adjust build hacks

####frameworks/av/
* 0be70d9 Merge "libstagefright: call release encoder instead of signalEOS" into av-aosp.lnx.2.0-dev
* 593be39 Merge "stagefright: ACodec: Handle temporal layered encoding error" into av-aosp.lnx.2.0-dev
* 27896f7 Rename dump methods to dumpState
* 2298c7f camera: Better fix for janky metadata issue

####frameworks/base/
* 3f8962f Frameworks: Allow/Prevent notification light in Zen mode (1 of 3)
* 33086de lights: Automatically generate an LED color for notifications
* eb63c6d NotificationManager: always restore identity on notification error
* 978eefa batteryservice: remove unneeded catch clause and fix build
* 9f8e600 batteryservice: Avoid exception if device doesn't support HVDCP
* 7256aa1 base: cm-iy adb notification icon
* 3c78674 SystemUI: add volume tones back
* 95b0c19 connectivity-service: fix/improve unique hostname
* d88569d Ensure DHCP requests have nonempty hostnames

####frameworks/native/
* d19c6a3 surfaceflinger: fix build for devices not using hwc2
* 5eaba80 surfaceflinger: Fix build for HWC2
* 1ae08f8 Rename dump methods to dumpState
* b7299fc Revert "input: Adjust priority"
* 1333305 SF: Fix a couple of Layer ref count issues
* edaf3dd Build SF executable with USE_HWC2 when needed
* d1e57a5 HWC2: Clear transform for SolidColor layers
* f0ae724 HWC2: Use SolidColor composition for DimLayer
* 4cde07e HWC2: Kill logspam for non-HWC virtual displays
* ee2712a HWC2: Fix virtual displays
* 2707893 HWC2: Don't set null handle for client layers
* 8544e46 HWC2: Hook up to BoardConfig variable
* a132204 HWC2: Skip validate/present if display is off

####packages/apps/CMParts/
* 20c904a PackageListAdapter: unbreak icons
* 29b043a ApplicationLightPreference: fix saving

####packages/apps/Settings/
* 46e6ea0 Settings: hook up volume tone preference to CMSettings

####packages/apps/SoundRecorder/
* 144767c SoundRecorder: Add AAC recording option

####packages/apps/crDroidSettings/
* 63f6465 Max Lockscreen Notification count [2/2]
* 04c2b4e crdroid: Add seekbar preferences

####system/core/
* d6164f2 Add color mode enums

####CRDroid Android Nougat source changes of 10-05-2016 End.

10-04-2016
====================

####Device specific Changes of 10-04-2016 Start:

####Device/Quark/
* b9ca84c Quark: init add iSu support this alows the user reboot the device with SU off then after the reboot SU will be on and in it's place so it can work

####Device specific Changes of 10-04-2016 End.

***

####CRDroid Android Nougat source changes of 10-04-2016:

####bionic/
* 569e6a1 bionic: fix scorpion architecture

####build/
* 5f806cb Merge tag 'android-7.0.0_r14' of https://android.googlesource.com/platform/build into cm-14.0
* 2d8d8a0 NDE63O

####device/qcom/sepolicy/
* 1900d6c Merge "Allow apps to find imscm service"
* 65c6fd6 Merge "Permissions needed for LOWI"

####external/icu/
* d14cd40 Merge tag 'android-7.0.0_r14' of https://android.googlesource.com/platform/external/icu into HEAD

####external/skia/
* a28e830 Merge tag 'android-7.0.0_r14' of https://android.googlesource.com/platform/external/skia into cm-14.0

####frameworks/av/
* c59a1cd Merge tag 'android-7.0.0_r14' of https://android.googlesource.com/platform/frameworks/av into cm-14.0
* 68f6ac4 Revert "Stagefright: update decoding times for recording with batch-input"
* ca3847d Remove incorrect forward declaration
* 4c6118b IMediaSource: Pack alignment of ReadOption struct
* 28aaf34 media: Fix graphic buffer leak.
* 27be8e6 cameraservice: Resolve message vs start/stop preview races
* 2c34b23 Stagefright: update decoding times for recording with batch-input
* f9e7cb7 stagefright: Setup B-frames for codecs
* 8ba2d0e camera: add ability for a device to specify MAX_CAMERAS
* a730055 camera: Workaround for GCC-compiled HAL3 drivers

####frameworks/base/
* 0a857ee Ignore loss of IPv6 provisioning when not avoiding bad Wi-Fi.
* ac97235 Slightly simplify IpManager#compareProvisioning.
* 79440ed Merge tag 'android-7.0.0_r14' of https://android.googlesource.com/platform/frameworks/base into cm-14.0
* 0d47dd9 Conditionally accept loss of on-link IPv6 DNS servers
* 5646d11 Refactor "avoid bad wifi" logic into a utility class
* 2ab5749 Download: Add support to manually pause/resume download

####frameworks/native/
* 6d460fc Merge tag 'android-7.0.0_r14' of https://android.googlesource.com/platform/frameworks/native into cm-14.0

####frameworks/opt/net/wifi/
* e8f2038 Merge tag 'android-7.0.0_r14' of https://android.googlesource.com/platform/frameworks/opt/net/wifi into HEAD

####frameworks/opt/telephony/
* d8f2d87 Merge tag 'android-7.0.0_r14' of https://android.googlesource.com/platform/frameworks/opt/telephony into HEAD

####hardware/ril/
* 3ca85c5 Merge tag 'android-7.0.0_r14' of https://android.googlesource.com/platform/hardware/ril into HEAD

####libcore/
* 4d18356 Merge tag 'android-7.0.0_r14' of https://android.googlesource.com/platform/libcore into HEAD

####packages/apps/CMFileManager/
* bd70b8a FileManager: Editor: Fix race on completion wait/notify

####packages/apps/CMParts/
* 307e598 CustomDialogPreference: Properly dispatch onClick from OnDismissListener

####packages/apps/Camera2/
* 47fb21e Camera2: only override power key
* 49896fc Camera2: Use new window manager flag for prevent system keys.
* 98be875 CameraSettingsActivity: Handle NPE when storage preference is already removed
* 70edf08 Fix writing to external storage.
* 6647bd1 Add Storage preference (1/2)
* bc9d59a Automatic translation import
* fe913b4 Fix crash if Exif-Tag buffer-length and component-count are both 0
* 8507a75 Camera2: Fix Undo button behaviour
* b1b83c5 Introduce a 'device plugin' concept.
* fb3541f Camera2: Remove google help preference
* 3de4978 Camera2: Add option to set max screen brightness
* 9985f87 Camera: Powerkey shutter (2/2)
* aa82a81 Camera: Disable Camera Launcher when both Front and Back sensors are not detected
* f96cce3 Camera2: Stop using GPS when going to background
* 868a19a Camera2: Remove settings preferences only once
* 3df7e5e Camera2: fix video recording for older drivers
* a9ca5c5 Camera2: Only autofocus before a snap if we are actually in "auto" mode.

####packages/apps/Dialer/
* 5c8ebb2 Merge tag 'android-7.0.0_r14' of https://android.googlesource.com/platform/packages/apps/Dialer into cm-14.0

####packages/apps/Email/
* 479bba9 Merge tag 'android-7.0.0_r14' of https://android.googlesource.com/platform/packages/apps/Email into HEAD

####packages/apps/Settings/
* d68b837 Import translations. DO NOT MERGE
* 849d4a0 Import translations. DO NOT MERGE
* 8a86efa Import translations. DO NOT MERGE
* 2570bda Import translations. DO NOT MERGE
* 8c21955 Merge tag 'android-7.0.0_r14' of https://android.googlesource.com/platform/packages/apps/Settings into cm-14.0

####packages/apps/Stk/
* b47c5fc Merge tag 'android-7.0.0_r14' of https://android.googlesource.com/platform/packages/apps/Stk into HEAD

####packages/apps/crDroidSettings/
* 8695cb8 Disable Lockscreen Media Art [2/2]
* 0d5d1bc Hide arrows in network traffic indicators [2/2]
* 6174cb2 Add OmniSwitch as option for default recents [2/2]
* d982c35 crdroid: Add option to disable Navbar[2/2]

####packages/providers/DownloadProvider/
* 2696562 DownloadProvider: Add support for manual pause/resume
* 383964e DownloadProvider: Display download speed in notification

####packages/providers/TelephonyProvider/
* 18149f0 Merge tag 'android-7.0.0_r14' of https://android.googlesource.com/platform/packages/providers/TelephonyProvider into HEAD

####packages/services/Telephony/
* 37822a4 Merge tag 'android-7.0.0_r14' of https://android.googlesource.com/platform/packages/services/Telephony into HEAD

####system/bt/
* 8587f4f Merge tag 'android-7.0.0_r14' of https://android.googlesource.com/platform/system/bt into cm-14.0
* 0aabc87 bt: Fix HCI driver selection logic for Qualcomm Bluetooth

####system/core/
* ddc7f29 Merge tag 'android-7.0.0_r14' of https://android.googlesource.com/platform/system/core into cm-14.0

####system/media/
* ee795e1 Merge tag 'android-7.0.0_r14' of https://android.googlesource.com/platform/system/media into HEAD

####vendor/cm/
* d53bff1 extract_utils: Add ability to set custom device guard
* 5f17315 extract_utils: Add ability to set custom vendor.mk name

####CRDroid Android Nougat source changes of 10-04-2016 End.

10-03-2016
====================

####CRDroid Android Nougat source changes of 10-03-2016:

####bionic/
* 81af26a linker: Make platform text relocations denial optional

####device/qcom/common/
* 0c5ba3c power: Remove ignore_hispeed_notif tuning
* 967b1ab power: Remove camera hints from 8996
* 0491d29 power: msm8960: Don't send min/max freq hint action ops
* fd04695 power: Simplify display_boost checks
* 9fb2889 power: Use monotonic time for interaction boost

####device/qcom/sepolicy/
* f043009 Allow apps to find imscm service

####external/ffmpeg/
* 2966fcd Merge branch 'release/3.0' of https://github.com/FFmpeg/FFmpeg into cm-14.0

####external/wpa_supplicant_8/
* 4b90e06 Promotion of wlan-aosp-service.lnx.2.0-00008.
* 0412416 Merge "mesh: Allow 160 MHz channel to be configured" into wlan-aosp-service.lnx.2.0-dev

####frameworks/av/
* 5dce676 omx: Improve debug messages for null buffers
* a17b968 Merge "NuPlayer: cancel pauseTimeout when tearing down offload"

####frameworks/base/
* abf9444 Forward port CM Screen Security settings (1/2)
* 0429215 keyguard: Allow disabling fingerprint wake-and-unlock
* 5c17aa2 camera: Tolerate errors in getHorizontal/VerticalViewAngle

####frameworks/opt/net/wifi/
* 8d36019 Promotion of wlan-aosp.lnx.2.0-00012.

####frameworks/opt/telephony/
* 29a3611 SIMRecords: If there's no EF_SPN record, fallback to EF_PNN

####packages/apps/Eleven/
* d130034 Avoid NPE

####packages/apps/Settings/
* f82d5a2 Settings: forward port lock pattern grid size (2/2)
* 85278a4 settings: Unbreak PIN scramble

####packages/apps/crDroidSettings/
* 4bdb00a Settings: Disable suggestions [3/3]

####system/bt/
* f3be845 Promotion of bt.lnx.2.1-00018.
* eeb0c5f bt: Select H4 HCI driver when QC bluetooth prop is unset
* 9fad9cc Merge "BT: Changing l2cap sock mutex lock type to static." into bt.lnx.2.1-dev
* 81d976e Merge "BT: Serialize stack shutdown, state change callback and cleanup" into bt.lnx.2.1-dev
* a48b898 Merge "BT: Calling HCI reset when Hardware error event occurs" into bt.lnx.2.1-dev
* cd62ccf GAP : PIN popup shown for dead legacy remotes
* d3974ad Merge "Update Interop datatbase to prevent preferred conn updates" into bt.lnx.2.1-dev
* 386994e Merge "Bluetooth: split-a2dp: APTx-HD support" into bt.lnx.2.1-dev

####system/sepolicy/
* 10dd040 sepolicy: Allow optional platform text relocations

####vendor/cm/
* 805a7a2 cm: config: Select the appropriate default alarm tone

####CRDroid Android Nougat source changes of 10-03-2016 End.

10-02-2016
====================

####Device specific Changes of 10-02-2016 Start:

####Device/Quark/
* aa2b0b9 Quark: init.power less aggressive boot with interactive
* 7fe4d3b Quark: selinux Reset to cm-13.0 default
* cc57cda Quark: system.prop clean up
* fe6a8cd Quark; media profile add missing 2160p enc
* 7d9b27a Quark: Fix safetynet verification of course without ROOT

####Device specific Changes of 10-02-2016 End.

***

####CRDroid Android Nougat source changes of 10-02-2016:

####device/qcom/common/
* 9155249 Rules to enable LTO for Adreno GFX driver.

####external/ffmpeg/
* 4c587bb android: Don't use Snapdragon LLVM when building
* a330615 vp9: fix a few signed integer left-shifts.

####packages/apps/CMParts/
* 17bd3a1 CMParts: Navigate backwards when up button is pressed

####packages/apps/crDroidSettings/
* 629fff1 Add option to disable auto brightness icon in brightness slider [2/2] and Add option to show slider
* f009dbf Statusbar Network Indicators source by chameleonos - omnirom - simpleaosp - optipop (thanks for sharing your works, guys! )
* 165140c crdroid: Vanilla package

####packages/providers/MediaProvider/
* e608748 Screenshots info is not updated when device is plugged in MTP mode

####CRDroid Android Nougat source changes of 10-02-2016 End.

10-01-2016
====================

####Device specific Changes of 10-01-2016 Start:

####Kernel/Quark/
* df7f93b Revert "selinux: Prevent init process enforcing selinux"

####Device specific Changes of 10-01-2016 End.

***

####CRDroid Android Nougat source changes of 10-01-2016:

####android/
* a2e16ed Revert "cm: Unfork x86 compilers"

####bionic/
* ad8a68c libc: allow forcing compilation with gcc

####frameworks/base/
* 45c9f84 Screenshots info is not updated when device is plugged in MTP mode

####hardware/qcom/media/
* f8f174f mm-video: venc: Correct a typo in variable name

####hardware/ril/
* 7f3f126 Allow board to provide libreference-ril

####packages/apps/AudioFX/
* 4bf669a audiofx: Don't check if strength is supported for bass boost
* b3e922e audiofx: Remove Ambient
* c20c00f Merge "AudioFX: Update copyright after OSS" into cm-14.0

####packages/apps/Bluetooth/
* 2cc1cf4 Promotion of bt.lnx.2.1-00017.

####packages/apps/Contacts/
* 64df2d1 Promotion of android_ui.lnx.2.1-00016.

####packages/apps/ContactsCommon/
* a9ffae1 Promotion of android_ui.lnx.2.1-00016.

####packages/apps/DeskClock/
* 34f9de6 Promotion of android_ui.lnx.2.1-00016.

####packages/apps/Eleven/
* ab9201c eleven: Fix crash when unplugging headphones

####packages/apps/Email/
* f7fe687 Promotion of android_ui.lnx.2.1-00016.

####packages/apps/Exchange/
* 9e2d7c4 Promotion of android_ui.lnx.2.1-00016.

####packages/apps/OmniSwitch/
* 315407a OmniSwitch: Change styles and colors to match frameworks
* f144522 OmniSwitch: fix screen pinning for N
* a063abc OmniSwitch: adjust thumb dimensions for N

####packages/apps/Settings/
* 829122e Revert "Open WiFi network when pull out the USB line."

####packages/apps/UnifiedEmail/
* 72eb5ae Promotion of android_ui.lnx.2.1-00016.

####packages/providers/ContactsProvider/
* ebc4401 Promotion of android_ui.lnx.2.1-00016.

####prebuilts/gcc/linux-x86/arm/arm-linux-androideabi-4.9/
* 48ef1e6 Add missing -androidkernel-readelf symlink

####system/bt/
* c260f5f Revert "Fix the command timeout issue with TX idle timer"
* 80cd1cf Promotion of bt.lnx.2.1-00017.

####CRDroid Android Nougat source changes of 10-01-2016 End.

09-30-2016
====================

####CRDroid Android Nougat source changes of 09-30-2016:

####android/
* eca3048 This is cm14, adapt repo init command
* ee9b40b cm: Graduate from staging

####device/qcom/sepolicy/
* dcde27f Merge "common: Remove the references to misc_device"
* 332edeb Merge "voiceprint: update configuration to address permission issue"

####frameworks/av/
* 16ea5b5 Promotion of av-aosp.lnx.2.0-00009.
* d35e664 libstagefright: call release encoder instead of signalEOS
* 9a8cc9e Merge "libmedia: correct latency computing of AudioRecord"

####frameworks/base/
* 7702400 Promotion of android-framework.lnx.2.0-00011.

####frameworks/native/
* 6ab69f0 Promotion of android-framework.lnx.2.0-00011.
* 2001b11 Build fix after CAF merge

####frameworks/opt/net/wifi/
* 5d37f69 Fix Crash for wifiP2pService when verbose log enabled

####frameworks/opt/telephony/
* fc5053f DCT: Tear down MMS+default connections raised by config_enable_mms_with_mobile_data_off

####hardware/qcom/audio-caf/msm8974/
* 889c0b3 hal: Fix device selection at start of the voice call
* 6cd0c61 Add AudioRecord timestamps

####hardware/qcom/display/
* 2290eb4 msm8960: copybit: Fix type conversion error for GCC 4.7

####hardware/ril/
* 6444b61 Fix RIL_CardStatus_v5 Parceling.

####hardware/ril-caf/
* a994849 Fix RIL_CardStatus_v5 Parceling.
* b0d6cd3 ril-caf: Allow using RIL version 10

####packages/apps/AudioFX/
* bd0f107 AudioFX: Update copyright after OSS
* f9467a9 AudioFX: Get rid of the DSPManager override

####packages/apps/Bluetooth/
* b70ddda Merge "Bluetooth: Send the state change before cleanup" into bt.lnx.2.1-dev

####packages/apps/Eleven/
* a8d01a3 Eleven: Set preferences on play

####system/bt/
* 6b77cf6 BT: Calling HCI reset when Hardware error event occurs

####system/core/
* ca7fdff Promotion of android-framework.lnx.2.0-00011.

####vendor/cm/
* 49b6048 Added option (-z) to generate a zipfile with the bugreport.
* 90db8ad sepolicy: Fix class* property trigger denial

####CRDroid Android Nougat source changes of 09-30-2016 End.

09-29-2016
====================

####Device specific Changes of 09-29-2016 Start:

####Device/Quark/
* cb5a24f quark: Remove ancient recovery property setup

####Kernel/Quark/
* 2b09d86 Merge branch 'cm-13.0' of https://github.com/CyanogenMod/android_kernel_motorola_apq8084 into cm-13.0

####Device specific Changes of 09-29-2016 End.

***

####CRDroid Android Nougat source changes of 09-29-2016:

####android/
* 6660006 cm: Unfork x86 compilers
* 52fded0 cm: Switch to CM GCC 4.9 forks

####bionic/
* 5acc9f7 bionic: Use a more simple strrchr for arm64
* c860e66 libc: AArch64: Tune memcpy
* 6861b5a libc: ARM64: add assembly strrchr
* fb0c2c6 libc: ARM64: improve performance in strlen
* cac9627 libc: ARM64: optimize memset.
* 8348cea libc: ARM64: Optimize memcpy.
* b63c7e6 libc: ARM64: remove bcopy from memset
* 69c0ced libc: arm: add optimized memchr implementation
* 86dc641 libc: Add Scorpion-optimized variant

####build/
* e572919 ninja: use host's ninja if it exists

####external/wpa_supplicant_8/
* fc3e35c Define a QCA vendor command to validate encryption engine

####frameworks/av/
* ce34146 avextensions: Fix build for non QCOM
* 26c4c3b Merge "Add bound checks to utf16_to_utf8"
* e172c11 camera: Allow devices to load custom CameraParameter code
* 4da982f Merge branch 'av-aosp.lnx.2.0.r5-rel' of git://codeaurora.org/platform/frameworks/av into cm-14.0
* 7168dce avextensions: Fill in QC feature support (part 1)
* a4e5143 stagefright: Trivial FFMPEG fixes

####frameworks/base/
* 77614f6 Merge "Add bound checks to utf16_to_utf8"
* 70cc60a Reset mCurrentUserId when fingerprintd died
* 3fce242 MountService: Prevent NPE with DropBoxManager
* 5dc47f9 Revert "SystemUI: Fix no emergency call button on lock screen"
* 552d81e Merge branch 'android-framework.lnx.2.0.r5-rel' of git://codeaurora.org/platform/frameworks/base into cm-14.0

####frameworks/native/
* 332364d Merge branch 'android-framework.lnx.2.0.r5-rel' of git://codeaurora.org/platform/frameworks/native into cm-14.0

####frameworks/opt/net/wifi/
* b99f96a Wifi: send CMD_IP_RECHABILITY_SESSION_END in L2ConnectedState

####frameworks/opt/telephony/
* 0145c06 Promotion of atel.lnx.2.0-00017.
* d6ff3e9 Merge branch 'atel.lnx.2.0.r5-rel' of git://codeaurora.org/platform/frameworks/opt/telephony into cm-14.0

####hardware/ril/
* e6ba7ff RIL: Fix CellInfo for RIL version < 12

####packages/apps/Bluetooth/
* d1a7ff4 Merge branch 'bt.lnx.2.1.r5-rel' of git://codeaurora.org/platform/packages/apps/Bluetooth into cm-14.0

####packages/apps/CellBroadcastReceiver/
* 00525d3 Promotion of atel.lnx.2.0-00017.
* 2e27af2 Merge branch 'atel.lnx.2.0.r5-rel' of git://codeaurora.org/platform/packages/apps/CellBroadcastReceiver into cm-14.0

####packages/apps/Contacts/
* b9ab67d Merge "Fix ClassCastException during monkey test"
* e96c995 Fix ClassCastException during monkey test

####packages/apps/Dialer/
* 49fb7e3 dialer: Hide SIP dial icon
* 6c97c16 Remove SIP dial icon in dialer for some carriers
* abbbf29 Merge branch 'atel.lnx.2.0.r5-rel' of git://codeaurora.org/platform/packages/apps/Dialer into cm-14.0

####packages/apps/Eleven/
* 52225c3 Eleven: Do not uppercase unnecessarily

####packages/apps/Settings/
* e7a578e Merge branch 'android_ui.lnx.2.1.r5-rel' of git://codeaurora.org/platform/packages/apps/Settings into cm-14.0

####packages/apps/Stk/
* aff944d Promotion of atel.lnx.2.0-00017.

####packages/providers/MediaProvider/
* 019696f Merge branch 'android_ui.lnx.2.1.r5-rel' of git://codeaurora.org/platform/packages/providers/MediaProvider into cm-14.0

####packages/providers/TelephonyProvider/
* 4cdb225 Merge branch 'android_ui.lnx.2.1.r5-rel' of git://codeaurora.org/platform/packages/providers/TelephonyProvider into cm-14.0

####packages/services/Telecomm/
* 76ab8f1 Merge branch 'atel.lnx.2.0.r5-rel' of git://codeaurora.org/platform/packages/services/Telecomm into cm-14.0

####packages/services/Telephony/
* d4bfdc2 Promotion of atel.lnx.2.0-00017.
* a88aa75 Merge branch 'atel.lnx.2.0.r5-rel' of git://codeaurora.org/platform/packages/services/Telephony into cm-14.0

####system/bt/
* e42c893 Merge branch 'bt.lnx.2.1.r5-rel' of git://codeaurora.org/platform/system/bt into cm-14.0
* 449aac4 Merge "Do not set uid_set to NULL in RFCOMM layer" into bt.lnx.2.1-dev

####system/core/
* 6866f14 Merge "Fix a memory leak in logcat binary"
* 5d448c6 Merge branch 'android-framework.lnx.2.0.r5-rel' of git://codeaurora.org/platform/system/core into cm-14.0

####system/vold/
* 03ffe9b Merge branch 'android-framework.lnx.2.0.r5-rel' of git://codeaurora.org/platform/system/vold into cm-14.0

####vendor/codeaurora/telephony/
* 305c42f Merge branch 'atel.lnx.2.0.r5-rel' of git://codeaurora.org/platform/vendor/codeaurora/telephony into cm-14.0
* e0a92fe Revert "IMS-VT: Add API to get CSretry config value"

####CRDroid Android Nougat source changes of 09-29-2016 End.

09-28-2016
====================

####Device specific Changes of 09-28-2016 Start:

####Device/Quark/
* fba58d3 Quark: overlay remove not existent flag
* a21f3f0 Automatic translation import
* fe6ee6d Quark: Update audio files add some extra VoLTE and BLUETOOTH values
* d56ca3d Quark: update SwimConfig Latest MM version
* 9b4b932 Quark: Update andsfCne latest MM version Signed-off-by: bhb27 <fglfgl27@gmail.com>
* 1a3fcc9 Quark: add touchScreen calibration file from shamu
* 449fb70 Quark: overlays extra VZW overlays
* f9532e2 Quark: init add one more volte flag net.lte.volte_call_capable This must be set automatic by the sistem but for some reason is be set to false

####Device specific Changes of 09-28-2016 End.

***

####CRDroid Android Nougat source changes of 09-28-2016:

####build/
* a18fb13 build: Allow both OpenJDK and OracleJDK by default

####device/qcom/sepolicy/
* 894035f Permissions needed for LOWI
* 748dd1f Merge "msmcobalt: file_context: Add file context for non-hlos mount points"

####external/ffmpeg/
* b9a1d38 Update for 3.0.4
* 8c43f32 avformat/avidec: Check nb_streams in read_gab2_sub()
* 77d5a23 avformat/avidec: Remove ancient assert
* fb7617d avformat/avidec: Fix memleak with dv in avi
* 82b5884 lavc/movtextdec.c: Avoid infinite loop on invalid data.
* e5bf7ab avcodec/ansi: Check dimensions
* 63f9516 avcodec/cavsdsp: use av_clip_uint8() for idct
* 7fefa41 avformat/movenc: Check packet in mov_write_single_packet() too
* a1f7712 avformat/movenc: Factor check_pkt() out
* f2f7d49 avformat/utils: fix timebase error in avformat_seek_file()
* 9357aa6 avcodec/g726: Add missing ADDB output mask
* 26a8fc1 avcodec/avpacket: clear side_data_elems
* b7b3b00 avformat/movenc: Check first DTS similar to dts difference
* d669b7f avcodec/ccaption_dec: Use simple array instead of AVBuffer
* 9259b7f avformat/mov: Fix potential integer overflow in mov_read_keys
* cb8a29f swscale/swscale_unscaled: Try to fix Rgb16ToPlanarRgb16Wrapper() with slices
* 6744d3f swscale/swscale_unscaled: Fix packed_16bpc_bswap() with slices

####frameworks/av/
* b1d0f3c Revert "audioflinger: don't call flush/resume if track is removed"
* 60a9f38 ffmpeg: Avoid QCOM-specific identifier

####frameworks/base/
* c83b898 Add bound checks to utf16_to_utf8

####frameworks/native/
* e01b89b Add bound checks to utf16_to_utf8

####frameworks/opt/net/wifi/
* 0d88c47 Promotion of wlan-aosp.lnx.2.0-00010.

####hardware/qcom/wlan-caf/
* 6d1aa56 Promotion of wlan-aosp.lnx.2.0-00010.

####hardware/ril-caf/
* 0a3bd6d RIL: Fix CellInfo for RIL version < 12

####libcore/
* 11a8bce Fix NPE when sending DatagramPacket
* dcd53e4 Add missing check for pendingConnectException in DatagramSocket.send()

####packages/apps/Bluetooth/
* acadee0 Promotion of bt.lnx.2.1-00015.

####packages/apps/DeskClock/
* d2b9639 Merge "DeskClock: Fix Force close caused by IllegalStateException error."

####packages/apps/Stk/
* eae040e Merge "Enable the STK when insert two sim cards" into atel.lnx.2.0-dev

####packages/apps/UnifiedEmail/
* bed0782 Merge "UnifiedEmail: the email auto exit"

####system/bt/
* 1944dc9 Promotion of bt.lnx.2.1-00015.
* 292e333 Add Gatt listen and adv mode support for Gatt Certification
* 02673f7 Bluetooth: split-a2dp: APTx-HD support

####system/core/
* 17afa90 Fix a memory leak in logcat binary
* 9e48806 libutils/Unicode.cpp: Correct length computation and add checks for utf16->utf8

####vendor/cm/
* 1d55ece kernel: Default to androidkernel toochains

####CRDroid Android Nougat source changes of 09-28-2016 End.

09-27-2016
====================

####Device specific Changes of 09-27-2016 Start:

####Kernel/Quark/
* 3fb7aad msm: kgsl: Defer adding the mem entry to a process
* 05d9d99 Linux 3.10.103
* a251b7f spi: spi-xilinx: cleanup a check in xilinx_spi_txrx_bufs()
* 192b772 stb6100: fix buffer length check in stb6100_write_reg_range()
* 064d845 isdn: hfcpci_softirq: get func return to suppress compiler warning
* e78c6fc net: rfkill: Do not ignore errors from regulator_enable()
* 348ae9d ALSA: oxygen: Fix logical-not-parentheses warning
* 3c46958 HID: hid-input: Add parentheses to quell gcc warning
* 65089da squash mm: Export migrate_page_... : also make it non-static
* 0d978fa be2iscsi: Fix bogus WARN_ON length check
* b5fce1f module: Invalidate signatures on force-loaded modules
* 9c8b000 dm flakey: error READ bios during the down_interval
* ef68fd1 ubi: Fix race condition between ubi device creation and udev
* 574baf7 ubi: Make volume resize power cut aware
* a0c67a81 metag: Fix __cmpxchg_u32 asm constraint for CMP
* 0aea323 ftrace/recordmcount: Work around for addition of metag magic but not relocations
* 2240c89 balloon: check the number of available pages in leak balloon
* 25c7501 netlabel: add address family checks to netlbl_{sock,req}_delattr()
* 902ec63 cifs: Check for existing directory when opening file with O_CREAT
* 77424d8 Bluetooth: Fix l2cap_sock_setsockopt() with optname BT_RCVMTU
* 716db1e s5p-mfc: Add release callback for memory region devs
* 6eb7495 s5p-mfc: Set device name for reserved memory region devs
* 7fa2f1e hp-wmi: Fix wifi cannot be hard-unblocked
* d2957c3 gpio: pca953x: Fix NBANK calculation for PCA9536
* 9d6a9ce net/irda: fix NULL pointer dereference on memory allocation failure
* 62bf6e2 fuse: fix wrong assignment of ->flags in fuse_send_init()
* 615948d block: fix use-after-free in seq file
* 22887e7 scsi_lib: correctly retry failed zero length REQ_TYPE_FS commands
* 8cc269e KEYS: 64-bit MIPS needs to use compat_sys_keyctl for 32-bit userspace
* 923d012 x86/mm: Improve switch_mm() barrier comments
* 6350773 sctp: Prevent soft lockup when sctp_accept() is called during a timeout event
* d0f97a9 net: mvneta: set real interrupt per packet for tx_done
* f383c31 ipr: Clear interrupt on croc/crocodile when running with LSI
* 333119e can: fix oops caused by wrong rtnl dellink usage
* 66f9ca0 can: at91_can: RX queue could get stuck at high bus load
* 0dfaa172 mmc: block: fix packed command header endianness
* cf7692c qeth: delete napi struct when removing a qeth device
* fe43543 ARC: use ASL assembler mnemonic
* 6fd957a ecryptfs: don't allow mmap when the lower fs doesn't support it
* 2126d49 Revert "ecryptfs: forbid opening files without mmap handler"
* 0a49803 xen/pciback: Fix conf_space read/write overlap check.
* 728f370 arc: unwind: warn only once if DW2_UNWIND is disabled
* 0f0979e fs/nilfs2: fix potential underflow in call to crc32_le
* 26fd29a s390/seccomp: fix error return for filtered system calls
* be76ca0 xen/acpi: allow xen-acpi-processor driver to load on Xen 4.7
* e2fe248 Fix reconnect to not defer smb3 session reconnect long after socket reconnect
* 079834e scsi: remove scsi_end_request
* 757f88a scsi: fix race between simultaneous decrements of ->host_failed
* fa52912 ALSA: timer: Fix leak in events via snd_timer_user_tinterrupt
* cd8d14f ALSA: timer: Fix leak in events via snd_timer_user_ccallback
* da357d9 ALSA: timer: Fix leak in SNDRV_TIMER_IOCTL_PARAMS
* c3df3f2 ALSA: ctl: Stop notification after disconnection
* 1cd2009 ALSA: au88x0: Fix calculation in vortex_wtdma_bufshift()
* 58a9f46 ALSA: dummy: Fix a use-after-free at closing
* 61834a7 tty/vt/keyboard: fix OOB access in do_compute_shiftstate()
* 057ad93 iio:ad7266: Fix probe deferral for vref
* 90da9c8 iio:ad7266: Fix broken regulator error handling
* a8379773 iio: accel: kxsd9: fix the usage of spi_w8r8()
* bd47886 staging: iio: accel: fix error check
* 51ce0da iio: Fix error handling in iio_trigger_attach_poll_func
* 8e0e8e1 base: make module_create_drivers_dir race-free
* 36faae8 tracing: Handle NULL formats in hold_module_trace_bprintk_format()
* 794baa6 kvm: Fix irq route entries exceeding KVM_MAX_IRQ_ROUTES
* c4e899d cdc_ncm: workaround for EM7455 "silent" data interface
* 1cf5e9d UBIFS: Implement ->migratepage()
* a6413bc mm: Export migrate_page_move_mapping and migrate_page_copy
* a823372 NFS: Fix another OPEN_DOWNGRADE bug
* 188ffc6 x86/amd_nb: Fix boot crash on non-AMD systems
* 8f2f80c kprobes/x86: Clear TF bit in fault on single-stepping
* bb89b5fa x86, build: copy ldlinux.c32 to image.iso
* 8470ac9 IB/mlx4: Fix the SQ size of an RC QP
* 0f92b0f IB/IPoIB: Don't update neigh validity for unresolved entries
* 2b7de51 IB/security: Restrict use of the write() interface
* d2e6ee5 IB/mlx4: Properly initialize GRH TClass and FlowLabel in AHs
* 088a100 mac80211_hwsim: Add missing check for HWSIM_ATTR_SIGNAL
* 870b277 mac80211: mesh: flush mesh paths unconditionally
* 3edb631 net: alx: Work around the DMA RX overflow issue
* 4c94e2d ipmr/ip6mr: Initialize the last assert time of mfc entries.
* f6e1bb4 sit: correct IP protocol used in ipip6_err
* 88f7022 crypto: scatterwalk - Fix test in scatterwalk_done
* 3966983 crypto: gcm - Filter out async ghash if necessary
* 10a2e01 crypto: ux500 - memmove the right size
* 9a17370 fix d_walk()/non-delayed __d_free() race
* e9f15e1 ecryptfs: forbid opening files without mmap handler
* 36b2181 parisc: Fix pagefault crash in unaligned __get_user() call
* dfb47c4 arm: oabi compat: add missing access checks
* a3a6ff2 ARM: fix PTRACE_SETVFPREGS on SMP systems
* 14795d2 KVM: x86: fix OOPS after invalid KVM_SET_DEBUGREGS
* e8027a9 xfs: skip stale inodes in xfs_iflush_cluster
* 5a14187 xfs: fix inode validity check in xfs_iflush_cluster
* e5988a6 xfs: xfs_iflush_cluster fails to abort on error
* b163ad5 dma-debug: avoid spinlock recursion when disabling dma-debug
* 3317fcd ext4: fix reference counting bug on block allocation error
* 06eefe9 ext4: short-cut orphan cleanup on error
* a6d436f ext4: don't call ext4_should_journal_data() on the journal inode
* 4670cb8 ext4: check for extents that wrap around
* 9d1320e ext4: verify extent header depth
* 4fc4a82 ext4: silence UBSAN in ext4_mb_init()
* 1001a78 ext4: address UBSAN warning in mb_find_order_for_block()
* 52ca69a ext4: fix hang when processing corrupted orphaned inode list
* e2a9d12 drm/radeon: fix firmware info version checks
* 8cca714 drm/radeon: Poll for both connect/disconnect on analog connectors
* af55390 drm/radeon: add a delay after ATPX dGPU power off
* 043e3b8 drm/radeon: fix asic initialization for virtualized environments
* 79c294c drm/fb_helper: Fix references to dev->mode_config.num_connector
* 5d8bfb9 drm/gma500: Fix possible out of bounds read
* 4b0b968 sunrpc: fix stripping of padded MIC tokens
* 53e08e5 powerpc/tm: Always reclaim in start_thread() for exec() class syscalls
* be4cf60 powerpc/pseries: Fix PCI config address for DDW
* 500ecdb powerpc/iommu: Remove the dependency on EEH struct in DDW mechanism
* e6bab32 powerpc/pseries/eeh: Handle RTAS delay requests in configure_bridge
* f9fbc21 powerpc: Use privileged SPR number for MMCR2
* 9b67963 powerpc: Fix definition of SIAR and SDAR registers
* 50f1b31 powerpc/book3s64: Fix branching to OOL handlers in relocatable kernel
* 1b0d4ae rtlwifi: Fix logic error in enter/exit power-save mode
* 6f6a5b7 PCI: Disable all BAR sizing for devices with non-compliant BARs
* 114e76b aacraid: Fix for aac_command_thread hang
* f5e56c0 aacraid: Relinquish CPU during timeout wait
* dc0a5ff ath5k: Change led pin configuration for compaq c700 laptop
* d57328f Input: xpad - validate USB endpoint count during probe
* 735b535 Input: wacom_w8001 - w8001_MAX_LENGTH should be 13
* 768835a Input: uinput - handle compat ioctl for UI_SET_PHYS
* 504def1 MIPS: KVM: Fix modular KVM under QEMU
* c5a17ea MIPS: Fix 64k page support for 32 bit kernels.
* ea19703 MIPS: ath79: make bootconsole wait for both THRE and TEMT
* f7413cc MIPS: Fix siginfo.h to use strict posix types
* 61ce5d2 MIPS: math-emu: Fix jalr emulation when rd == $0
* baa9a6e MIPS: KVM: Propagate kseg0/mapped tlb fault errors
* 81491e9 MIPS: KVM: Fix gfn range check in kseg0 tlb faults
* f87eebf MIPS: KVM: Add missing gfn range check
* 5ad9931 MIPS: KVM: Fix mapped fault broken commpage handling
* a51d481 tcp: consider recv buf for the initial window scale
* 5385d26 tcp: record TLP and ER timer stats in v6 stats
* 08c56d4 tcp: make challenge acks less predictable
* 8d48e87 tmpfs: fix regression hang in fallocate undo
* dcc0a98 tmpfs: don't undo fallocate past its last page
* b7d1aa1 libceph: apply new_state before new_up_client on incrementals
* 3e60b4e HID: hiddev: validate num_values for HIDIOCGUSAGES, HIDIOCSUSAGES commands
* a077a0e printk: do cond_resched() between lines while outputting to consoles
* 64a9be8 mm: migrate dirty page without clear_page_dirty_for_io etc
* ea8a7d30 KEYS: potential uninitialized variable
* d377002 cdc_ncm: do not call usbnet_link_change from cdc_ncm_bind
* 485a73b pipe: limit the per-user amount of pages allocated in pipes
* 94f800c x86/mm: Add barriers and document switch_mm()-vs-flush synchronization
* a7ad2f4 usb: renesas_usbhs: protect the CFIFOSEL setting in usbhsg_ep_enable()
* fe60528 usb: musb: Ensure rx reinit occurs for shared_fifo endpoints
* 48918d9 usb: musb: Stop bulk endpoint while queue is rotated
* af8c073 USB: serial: option: add support for Telit LE910 PID 0x1206
* 28dc9ac USB: EHCI: declare hostpc register as zero-length array
* 444eeff USB: fix up faulty backports
* bc6e77b USB: usbfs: fix potential infoleak in devio
* 40f1b37 USB: fix invalid memory access in hub_activate()
* 4637ff0 udp: properly support MSG_PEEK with truncated buffers
* ca0776f PCI/ACPI: Fix _OSC ordering to allow PCIe hotplug use when available
* c446620 signal: remove warning about using SI_TKILL in rt_[tg]sigqueueinfo
* 5041ef9 perf/x86: Fix undefined shift on 32-bit kernels
* 4adebaf perf/x86: Honor the architectural performance monitoring version
* d4bad96 netfilter: x_tables: introduce and use xt_copy_counters_from_user
* 5281901 Revert "netfilter: ensure number of counters is >0 in do_replace()"
* c83bbf2 netfilter: x_tables: do compat validation via translate_table
* 139661a netfilter: ensure number of counters is >0 in do_replace()
* efcd494 netfilter: x_tables: xt_compat_match_from_user doesn't need a retval
* 986016c netfilter: ip6_tables: simplify translate_compat_table args
* c6611db netfilter: ip_tables: simplify translate_compat_table args
* 097436c netfilter: arp_tables: simplify translate_compat_table args
* 485c514 netfilter: x_tables: don't reject valid target size on some architectures
* 4850c3a netfilter: x_tables: validate all offsets and sizes in a rule
* 5241829 netfilter: x_tables: check for bogus target offset
* 39e2816 netfilter: x_tables: check standard target size too
* 1014b0f netfilter: x_tables: add compat version of xt_check_entry_offsets
* 0bd075d netfilter: x_tables: assert minimum target size
* d35b5f4 netfilter: x_tables: kill check_entry helper
* 954c513 netfilter: x_tables: add and use xt_check_entry_offsets
* e600003 netfilter: x_tables: don't move to non-existent next rule
* 81b1c25 netfilter: x_tables: fix unconditional helper
* dbb381f netfilter: x_tables: make sure e->next_offset covers remaining blob size
* 04c5a1a netfilter: x_tables: validate e->target_offset early
* 34dc117 x86, asmlinkage, apm: Make APM data structure used from assembler visible
* 5bcde1f X.509: remove possible code fragility: enumeration values not handled

####Device specific Changes of 09-27-2016 End.

***

####CRDroid Android Nougat source changes of 09-27-2016:

####android/
* ce1731e Use our intel libwsbm fork as well

####device/qcom/sepolicy/
* c78d473 Promotion of sepolicy.lnx.2.0-00039.
* 5f51a1b Merge "sepolicy: Add set property permission for irq balance"

####external/stagefright-plugins/
* fdc0d6b stagefright-plugins: Avoid QCOM-specific identifier

####frameworks/av/
* 3658650 camera: Disable extra HDR frame on QCOM_HARDWARE
* 8309af3 camera: Don't segfault if we get a NULL parameter
* 884d6e2 NuPlayer: cancel pauseTimeout when tearing down offload

####frameworks/base/
* 595271a Add VoLTE preferred function control flag

####frameworks/opt/net/wifi/
* 1a81b1c Merge "Wifi: provide runtime logging option in WifiP2pService" into wlan-aosp.lnx.2.0-dev

####packages/apps/Bluetooth/
* e8be58b Merge "OPP: Calculate file size if not provided." into bt.lnx.2.1-dev

####packages/apps/UnifiedEmail/
* bdad984 UnifiedEmail: the email auto exit

####system/bt/
* 57b7e32 Merge "GAP: Host sending two sdp req during legacy pairing" into bt.lnx.2.1-dev
* 6b1a2e8 Merge "SDP: Crash in sdp due to invalid length" into bt.lnx.2.1-dev
* 298039c Merge "Bluetooth: Set alarm's queue to NULL on alarm expired" into bt.lnx.2.1-dev

####CRDroid Android Nougat source changes of 09-27-2016 End.

09-26-2016
====================

####CRDroid Android Nougat source changes of 09-26-2016:

####android/
* 38966c7 Use correct project names
* e1cbd82 Use our forks for some intel/hw projects
* 9a3d9f8 Add Exchange support

####build/
* cbfe900 Move CM build additions to vendor/cm/build
* b9c8dec build: use the system's ccache by default
* 2d8e2fe support macOS sdk 10.12

####device/qcom/sepolicy/
* 992e1f7 msmcobalt: file_context: Add file context for non-hlos mount points
* 0957aad Merge "selinux: restorecon interactive sysfs files before use"
* 8a64f1b sepolicy: Add set property permission for irq balance
* b4b9228 Merge "sepolicy: restore persist-time file"

####external/ebtables/
* 8b1e493 ebtables: Convert to standalone build

####external/toybox/
* b5e7cfb Merge branch 'master' of https://android.googlesource.com/platform/external/toybox into cm-14.0

####frameworks/av/
* 7aa2ae7 Stagefright: avc_utils: handle invalid sample aspect ratio
* d049e94 stagefright: ACodec: Handle temporal layered encoding error
* 37e5290 libmedia: correct latency computing of AudioRecord
* b08efcd Add bound checks to utf16_to_utf8
* f610edb audiopolicy: fix compiling for legacy audio
* 0e576a8 audiopolicy: Handle legacy startOutput on output command thread too
* 49f9dd3 libstagefright: squash exynos4 support
* a52d20f stagefright: fix finding hardware codec
* d1fb88e libcameraservice: add missing check for entry count

####frameworks/base/
* 700a654 Merge "Keyguard: Hide emergency button in OOS"
* 3f09ab2 Fix volume keys wakeup status handling
* d01b75d SystemUI: Remove nav bar and status bar options from SystemUI Tuner
* d5ac081 SystemUI: Disable SystemUI tuner toggle
* 895b9b5 KeyguardSimPinView: don't send dummy request to get remaining pin
* 763e669 Revert "SystemUI: Show percentage of battery"
* f6df92c Revert "Support to show long or short name in SystemUI."

####frameworks/opt/net/wifi/
* 0bf303d Merge "sap: validate country code while turning on SAP" into wlan-aosp.lnx.2.0-dev
* cc03361 Wifi: provide runtime logging option in WifiP2pService
* bcaedb7 gbk2Utf: fix comparison error

####frameworks/opt/telephony/
* a29fe5f Telephony: Use regular poll state when radio off for RIL versions < 10

####packages/apps/CMParts/
* 04518a5 cmparts: Add display rotation settings
* 670a1b9 cmparts: Fix profiles ringtone setting
* cd4f0ee cmparts: Anonymous stats
* 362d0d6 cmparts: Add contributors cloud

####packages/apps/CellBroadcastReceiver/
* 79aaaef CellBroadcastReceiver: Add Chinese strings in CellBroadcast.

####packages/apps/DeskClock/
* 5bede99 DeskClock: Fix Force close caused by IllegalStateException error.

####packages/apps/Email/
* 457c43e Add account
* 9ab10d0 email: Fix merge issue
* b602aa5 Automatic translation import
* 64a9ff7 Automatic translation import
* 68bbf80 Automatic translation import
* 21e9564 Automatic translation import
* e941219 Automatic translation import
* 4bc1ea6 Automatic translation import
* 5d514e3 Automatic translation import
* 1132531 Automatic translation import
* 1a6848e Automatic translation import
* 1e31c82 Automatic translation import
* ec3edf9 Improve notification coalescence algorithm.
* f8522e3 email: junk icon
* e9cef2a email: return default folder name for subfolders
* 890bb33 Automatic translation import
* 14874ad Automatic translation import
* 011e389 Email: Clean duplicated WRITE_CONTACTS permission
* 88bd166 Email: Fix the ActivityNotFoundException when click "Update now"
* 286bbd9 email: Add an ActionBar to the mail app's PreferenceActivity
* e717222 Automatic translation import
* 221e217 email: fix empty body update
* 27bb53b Automatic translation import
* d187330 Automatic translation import
* 2a1b4ce Automatic translation import
* 7a11a09 Automatic translation import
* 9fbef3f Automatic translation import
* c46cd8a Automatic translation import
* 32bfa57 Automatic translation import
* 7fea10c Automatic translation import
* 1dff3ec Automatic translation import
* 910b7db Allow download of compressed attachments.
* b440fed Automatic translation import
* c6108df Don't cancel PendingIntents used for AlarmManager.
* cbbe27b Optimize connection loss and re-gain behaviour.
* 4670a8a Refine thread handling.
* 34bf22e Properly unregister alarm manager callbacks.
* 5d7e6e0 Use AlarmManager to schedule an IDLE connection restart.
* ed5f51f Don't auto-register IDLE when gaining connection.
* 3304d2b Do less work on IDLE refresh.
* 1703c96 Improve debug logging.
* 53c163c Automatic translation import
* d52f87e Use an inexact timer for the IDLE refresh.
* 79cf54e Don't throw a NPE when operating on a destroyed list.
* fc369d4 Fix some more argument order issues.
* f1ffd77 Simplify logic.
* be08403 Fix some typos.
* 2be1458 Don't solely rely on the presence of RECENT for checking for new mail.
* d188c9a Don't re-sync when refreshing the IDLE connection.
* 9a172d3 Fix crash when attempting to view EML files.
* ab9f146 Reset idling flag when cancelling early due to being cancelled.
* 197e557 Add some debug statements.
* bcd5f1d Assign debug tags to IMAP communication output.
* db318fa Fix argument order.
* 52a993a Simplify code.
* 4c2589a Automatic translation import
* a7faeea email: catch the correct exception while closing the buffers
* 0f50254 Fix ArrayIndexOutOfBoundsException.
* 26c71c5 email: fix NPE
* f81a359 Automatic translation import
* 3330c9a EmailTests: fix api change
* aef745a email: fix tests
* a419688 email: fix Exchange sync frequency account setup
* e374278 Automatic translation import
* 44d89d1 email: imap push
* 2aae2a4 Automatic translation import
* 1985a97 Automatic translation import
* 422a2e2 email: fix Account table creation
* 7d99f28 email: custom notification lights
* a8b82bc Automatic translation import
* 4696b1d email: fix eas autodiscover
* d9ee1bb Fix NPE in getHierarchicalFolder
* 1cf766c email: finish the settings activity after delete its account
* 5a25aa5 Automatic translation import
* 237f18f Automatic translation import
* 0c798d7 Automatic translation import
* 79111be Update strings for crowdin
* f69999b email: support per-folder notifications
* 245f569 email: support for auto-sync multiple IMAP folders
* 98fd21e email: add an option for delete the account
* ad39641 email: don't block extras database
* 01cad8b email: suggested contacts
* e827c99 Fix crash issue when trying to setup an IMAP/POP3 account
* d15d183 Automatic translation import
* 60f0173 Don't fetch deleted messages from IMAP folder
* e5da164 email: start handshake before hostname verification
* 64a0845 email: add support for Server Name Indication (SNI)
* cf7fd11 Email: Update the widget preview image
* 6ea6eff DBHelper: Support upgrades from CM11

####packages/apps/Exchange/
* 3026e28 Automatic translation import
* 0ffc8b9 Automatic translation import
* 5e05a61 Automatic translation import
* 1baadd4 Automatic translation import
* 9bc8d22 Automatic translation import
* 67918f0 Automatic translation import
* f2dea5f Patch Exchange Autodiscover Code for Security Issue
* e4b351f Fix authentication error notification click handling.
* 0c33445 exchange: imap push
* c490526 Automatic translation import
* e5ceb02 exchange: fix eas autodiscover
* 6c2d431 exchange: fix typo in switch case flow
* 2252150 Display model name on exchange server and exclude illegal characters
* b814dc7 exchange: serialize the account parcelable before using with AlarmManager
* 16c0c08 Automatic translation import

####packages/apps/Gallery2/
* b952550 SnapdragonGallery: Fix force closed when streaming opened with gallery
* f8fd4e9 SnapdragonGallery: optimize SlideShow start speed
* 583a1a5 SnapdragonGallery: Fix flicker while launching any video.
* 2f324dc SnapdragonGallery:Fix gallery crash while loading content
* 11727bd SnapdragonGallery: Fix crash when slide up to delete photos
* 75d0134 SnapdragonGallary: Fix the interface flash when click widget.
* 2103f9c Gallery2: use even width and height for makeup
* a2554c4 Gallery: fix white screen after rapid scrolling
* c07b598 Gallery2: Fix NullPointerException when edit picture.
* b4dd7d5 Gallery: fix lock/unlock order
* fbc9d09 Gallery2: Fix the picture display error after doing rotate operation.
* c9611fe Gallery2: Fix force closed when print deleted picture.
* b750059 Gallery: faster texture upload
* 0f34582 Gallery: fix a memory leak
* 693644a Gallery2: Fix force closed when input long size at Export Flattened Image.
* 2a9c5cd Gallery2: Fix picture is different when changes font size
* c9726f4 Revert "Gallery2: Set PhotoPage GL root reset when rotate"
* 6bd8f20 Gallery: fix error when license expires
* 454b156 Gallery2: Fix the image add to the status bar.
* bde9682 Gallery2: set module privileged in Android.mk to delete photos on SD card.
* 581d072 Gallery2: fix photo widget has not sync after delete the photo.
* 518ab3c Gallery: fix an ANR in slide show
* bffeedc Gallery: improve timeline loading performance
* 866e9f4 Gallery2: Fix NullPointerException when tap one picture/video
* 8fc37fd Gallery2: Remove some functions of crop model in editor interface.
* 3cb9c16 Gallery2: Fix crop size changed after rotate phone.
* a7f3fcc Gallery: improve timeline loading performance
* ccb7f0c Gallery2: fix actionbar display abnormal return from photo edit.
* 4e874a0 Gallery2: fix doPrepared() not called when open video from screen off.
* e5a6ac8 Gallery2: fix flicker when set sharpness in photo editor.
* 5b1dd64 Gallery2: fix display abnormal when rotate screen after set font scale.
* 18bf9a7 Gallery2: Add "keyboard" in MovieActivity's configChanges.
* f2eeebc Gallery2: Remove setting option and move slideshow button.
* 59c0acc Gallery2: Modify the UI of audio effect.
* d8b1e9a Gallery2: fix function of back button in top left corner.
* 20df5ab Gallery2: fix ConcurrentModificationException in MediaSet.java.
* f73dfe7 Gallery2: fix the done button no response.
* 3a52f34 Gallery2: fix permission issue
* 2bb86a6 Gallery2: fix server timeout prompt not shown if mStreamingType is HTTP.
* 8ab6270 Gallery2: Fix null pointer exception when select "Color".
* cdf68d7 Gallery2: don't start on bootup
* 25b132e Gallery2: fix ANR in TileImageView.freeTextures().
* a9d1121 Gallery2: Add sub_id on Settings.ACTION_APN_SETTINGS Intent.
* 33aa94e Gallery2: fix display abnormal when openning photo in MMS attachment.
* 90c0a79 Gallery: Add mime type to support TS format files.
* e7ea6c7 Gallery2: Fix the superposition of two images issue
* 4c09417 Gallery2: Auto pause and replay video when audio focus changed.
* 67b1d3c Gallery2: fix video play abnormal when screen is locked.
* 1a24eb5 Gallery2: Release MediaPlayer when the error occurred.
* 2548ff0 Gallery2: Fix screen flicker after wake up.
* 4d26b20 Gallery2: Modify the color of color_chooser_unslected_border.
* 395eb91 Gallery2: Avoid showing error dialog multiple times
* 0bc0e4e Gallery2: Fix can't show the thumbnails when the storage full
* 26091be Gallary2: Change the background color of HistogramView.
* 6f146aa Gallery2: Fix FATAL EXCEPTION when deleting some images in list view.
* 4218085 Gallery2: fix a Gallery2 crash when copy images by file manager.
* f662bb0 Gallery2: fix the bug that only delete parts of photos when select all.
* 4ff0a97 Gallery2: do not set the background to null for video
* 1688e8d Gallery2: fix crash when edit a photo
* 57de30c Gallery2: Fix to make share function work normally.
* 04b7546 Update start and end duration in progress bar text view
* 630cefe Gallery2: Add a dialog for share item number
* 8ef3d2e Gallery2: fix issue in readTag when parse Exif
* 0272aeb Gallery2: cut some menu items if current page is single item
* 015e742 Gallery2: Fix no automatically scrolling bug
* 03645c3 Gallery2: Remove global audio config for speaker on feature
* a5a214b Gallery2: invalidate album view even only size changed
* dc9c28c Gallery2: Change 'Mb' to 'MB'
* 9e32383 Gallery2: Fix Movie player crash for SBC8016
* f1adbef Gallery2: Change size of text in export dialog
* c4ef4bf Gallery2: Fix text chopped in Step Settings.
* c74af1f Gallery2: Gallery2 can't show the newest picture
* 90a69d7 Gallery2: Remove wait when notify dirty
* ad1c25a Gallery2: Notify dirty after update content
* f17a360 Fix jni dependencies
* 170d01e Gallery2: fix crash if disable gallery's storage permission in settings.
* b3d0bd3 Gallery: runtime permission check
* ca9e7e7 Fix merge issue
* fb65875 Gallery2: Fix no android.permission.INTERACT_ACROSS_USERS in guest mode.
* 4015abe Automatic translation import
* f784b73 Gallery: Remove more possible NPEs
* 436ff13 Gallery: Make sure no NPE happens
* f39136a Gallery: Try to open existing camera
* fda845a Automatic translation import
* 3a6fe1e Automatic translation import
* 0864e6b Automatic translation import
* 2c124c9 Automatic translation import
* b6f10d0 Automatic translation import
* 748a6d9 Automatic translation import
* f41f647 Automatic translation import
* b50bd46 Automatic translation import
* cb2fa29 Automatic translation import
* 3f27616 Automatic translation import
* 6a72258 Automatic translation import
* 3bdcad6 Automatic translation import
* 0020bf5 Automatic translation import
* eda2c52 Revert "Gallery2: Properly declare the own permissions"
* d092bdf Gallery2: Properly declare the own permissions
* 46a0f0b Revert "Gallery2: Enable Suspend/Resume"
* 76027fd Gallery2: Revert DRM feature
* 28a3629 Automatic translation import
* e4d89ec Disable progaurd flags to support java compilation.
* e672890 Automatic translation import
* d2c2acd Automatic translation import
* 5615444 Move & improve CAF strings
* 47a32be Gallery2 : Delete and Details options are not visible on Camera preview
* e750a8d Gallery2 : Video share option is not working
* 6b7a31e Gallery2 : Drm file can be set as wallpaper
* c0c6d36 Gallery2 : Drm lock icon added on Photo widget for drm content
* 5032efe Gallery2 : GIF animated drm file can be visible in Gallery app
* a5d008a Gallery2 : Uses internal Drm image decoder api in Gallery app
* 2c77fb5 Gallery2 : Added support for Oma drm (CD and SD)
* 94ae7b1 Gallery2: Make Gallery2 support OMADRM feature
* 74169db Gallery3d : Fix CROP_ACTION for third party apps
* 0a41a59 Automatic translation import
* f10e3d0 Automatic translation import
* 06eaf89 Automatic translation import
* cf344c4 Automatic translation import
* ab656c5 Automatic translation import
* 7020d26 Automatic translation import
* a26bbff Automatic translation import
* 35c3f10 Automatic translation import
* 8224ff6 Gallery2: Intents for image/video directory viewing/picking
* f515e0f Automatic translation import
* 22c1e32 Photo Gallery widget: fix NPE in getViewAt
* 3fe3d98 Automatic translation import
* d6de525 Automatic translation import
* 5bb11fc Automatic translation import
* e2bb9f6 Automatic translation import
* 32be2dd Gallery2: Fix crash when Bluetooth service is disabled
* 6b5a336 Add Storage preference (2/2)
* ab22e23 Automatic translation import
* 3a8598e Automatic translation import
* d1934db Gallery2: Use a slimmed down manifest on .inc builds
* 05a02e3 Gallery2: Fix RTL album picking
* 61e43a0 Automatic translation import
* cf76933 Automatic translation import
* 0c2e738 Automatic translation import
* 995f92f Automatic translation import
* 802b48f Automatic translation import
* 1629ed3 Automatic translation import
* 07f5dd9 Automatic translation import
* b99c548 Revert OMADRM feature.
* fa605f3 gallery: Remove duplicate string
* b8c7be9 Automatic translation import
* 3febe5b Automatic translation import
* ad4e4ac Automatic translation import
* 8a0b717 Automatic translation import
* b6cc962 New Material icon
* 03b818e Add record time to details view
* 1df0d4f Fix crash of gallery on showing details
* cbe58bb Reduce logspam in video player
* 7e1f68d gallery: use inJustDecodeBounds in ImageFilterBorder
* e6bbe4c Gallery2 : Store DATE_TAKEN as milliseconds
* f8dd438 Camera: Fix out-of-order operations while setting up the editor
* 4b42167 Camera: Ensure background edition complete on back Key
* 910bf65 Gallery : Filter picasa specific options
* fd99813 Revert "Gallery2: The settings in the gallery is blank."
* 42c4176 Gallery2: Modify AOSP EL translations
* 9c192a9 Gallery2: Remove Chinese CAF translations
* 84f260a Gallery2: Set untranslatable
* c6ca05d Gallery2: Remove unused strings
* efb8fe3 Gallery2: Improve strings
* 41b1159 Gallery2: move CAF strings to codeaurora_strings
* 9aa5681 Gallery2: Make grids scroll vertically by default
* c85dbe4 Gallery : Remove DialogPicker theme in v21
* 963b9f3 Gallery2: More material for filtershow
* 4d2a3a1 Add clean step after recent changes
* 3a5f740 Gallery2: Materialization
* 5d0fb30 Revert "Gallery2: reduce post delay time"
* c13b38c Gallery2: reduce post delay time
* 2731eee Gallery2: Fix wake up the screen, the video does not continue to play.
* cf1f97f Gallery2: Don't bundle beautification libraries
* 6e51988 Gallery2: Remove wait when notify dirty
* ad20a62 Gallery2: Remove the 'Make available offline'
* 081af36 Gallery2: Move files to the correct location
* c5fec10 Modify:Gallery2 for branch Gallery2
* d3c8e03 Gallery2: Add "No faces" strings
* 1b55af9 Gallery2: Gallery2 resources for beautification feature
* 9e6c109 Gallery2: Set video view visible
* 275d7d3 Gallery2: set the progress bar when we pause the video
* 12599ee Gallery2: Pause video when dialog shows
* b60ba20 Gallery2: Menu options list disappears very fast
* 2b71743 Gallery2: Allow edit if launched from Snapcam
* a5c53a3 Gallery2 - Add support to pass in a playlist along with video to play
* eac5bbf Gallery2: Translate image draw to Chinese
* e1051bd Galler2 : Load onResume on separate thread
* a17692f Gallery2: Enable Suspend/Resume
* fc5e6c2 Gallery2: request thumb if fail to get region decoder
* 595d874 Gallery2 : Added support for Oma drm (CD and SD)
* 0884006 Gallery2: Notify dirty after update content
* fc496f9 Gallery2: Seek to trim start time only once when playing
* 4806d5a Gallery2: Fix force close issue when mute some videos
* 356da48 Revert "Gallery2: Grant permission to read/write files of Settings."
* 49ca5f7 Gallery2: Set PhotoPage GL root reset when rotate
* ebfe053 Gallery2: Grant permission to read/write files of Settings.
* 8271e26 Gallery2: Edit picture during mount SD
* 33b5c30 Gallery2: Fix Gallery2 crash caused by monkey test.
* b2fb2ca Gallery2: Make Gallery2 support OMADRM feature
* 81156e4 Gallery2: Set APN setting intent's name
* fe2de81 Gallery2: Set read only image unEditable
* d5d6791 Gallery2: Fix color chooser
* 2c74e94 Gallery2: Add null pointer judgement for monkey
* 08093f7 Gallery2: fix the video playback after system language changed
* 6edf1e9 Gallery2: Pause music playback while playing video
* 569e18e Gallery2: Add leave selection mode judgement
* 3b09191 Gallery2: Fix crop after straighten bug
* 4f91d2e Gallery2: Fix force close issue when trim video
* dbe158b MoviePlayer: prevent resume dialog for live streaming
* e7a54c2 Gallery2: Gallery force close during Customer Monkey test.
* 8558b89 Gallery2: Clear Bookmark when complete video play
* 34a0bce Gallery2: Fix menu bar layout display error in portrait mode
* f6760ce Gallery2: Fix menu display inconsistent with its cluster
* 97f4ffa Gallery2: Fix cropped picture cannot be saved.
* e925d69 Gallery2: Play all video file can pre/next in FileExplorer
* bf498d5 Gallery2: Change method for Filter compare
* cf62035 Gallery2: Fix monkey test fail
* 7f52454 Gallery2: Fix undo button enable condition
* 3cb3316 Gallery2: fix app crash when there is no map app
* aca38fe Gallery2: Displayed titles in ActionBar during video playback
* 0af96b8 Gallery2: Set default value for server timeout
* 7464812 Revert "Gallery2: reduce post delay time"
* e711e29 Gallery2: Fix photo widget display black when no picutures.
* d95535c Gallery2: don't pause background music perminently
* bf84c72 Gallery2: Fix file exist in SD card when delete from Gallery
* 3de9cda Gallery2: Sign SIM card number for Mobile Data to Setting
* 5d57a56 Gallery2: reduce post delay time
* 86da7a4 Gallery2: add extra mimetypes to gallery manifest
* e23d181 MoviePlayer: Flush UI display after suspend/resume
* 148cc92 Gallery2: Add audio output switcher between headset/speaker
* a652a2e Gallery2: Prompt inf does not translate to Chinese.
* 3d81a86 Gallery2: The settings in the gallery is blank.
* c5edc4b Gallery2: Make forward/rewind button grey when stopVideo
* f8c655a Gallery2: Fix the border name display abnormally
* 363d1cd Gallery2: fix time text display issue
* 3960d72 Gallery2: fix can not add gallery widget to home screen
* 1147207 Gallery2: Make icon display completely.
* e55f5a9 Gallery2: Cropped video seek bar pointer.
* 4d8d1df Gallery2: Reginal requirement for RTL
* 0a6e19a Gallery2: Reginal requirement for RTL
* b9ecac4 Gallery2: Fix Gallery crash when exit playing gif pic.
* 3bae8c1 Gallery2: Fix the original picture not display after edit.
* 6b57f9e Gallery2: Fix FC while editing streaming settings in Gallery
* 62e50a1 Gallery2: suppress proguard false alarm
* 70a08f5 Gallery2: Fix batches of issues in movie effects
* f79bc89 Gallery2: Customize features for regional package
* 7c75f4d Gallery2: add some video features
* 26eaeef Gallery2: add some video features
* 31c9496 Gallery2: support live streaming and bookmarks
* ba91269 Gallery2: support live streaming and bookmarks
* 37182cc Gallery2: support stereo/single track play mode
* cef0cea Gallery2: support stereo/single track play mode
* 8f595f1 Gallery2: support loop/single video play mode
* 98125eb Gallery2: support loop/single video play mode
* 336cb16 Gallery2: support audio effects during video play.
* 1e96df7 Gallery2: support GIF animation
* e990db1 Gallery2: support GIF animation
* 33a8419 Gallery2: Support HSCI screencolor settings use
* 17107c5 Gallery2: avoid the crash of gallery during trimming video
* e7f8dec Fixed NullPointerException when EXIF data is invalid
* 313f4e8 Handle exception thrown for invalid track formats
* 7229533 Use WeakReferenes to reduce Bitmap memory footprint
* a9e5eb8 Gallery2: Fix crash for unsupported format on mute operation
* 2e9ec55 Gallery2: add support for the DASH mimetype

####packages/apps/Settings/
* 24c4424 settings: Add rotation settings
* efb6831 settings: Add contributors cloud to device info
* df1728c Settings: Add CM Updater

####packages/apps/Stk/
* 6f99984 Enable the STK when insert two sim cards
* 7868872 Update the stk name for TIM-IT

####packages/apps/UnifiedEmail/
* 5c2c15c MimeUtility: ensure streams are always closed
* a922724 Automatic translation import
* 80f24b2 Automatic translation import
* 546a83c Automatic translation import
* 3e9e20b Automatic translation import
* 17a4967 Automatic translation import
* 12ba8d9 Automatic translation import
* 10f898e Automatic translation import
* 39ad702 Automatic translation import
* 5c33db6 Automatic translation import
* 199129c Automatic translation import
* 04a92d1 Remove mail signatures from notification text.
* 73fab7a unifiedemail: junk icon
* 8adf5b5 email: allow move/copy operations to more system folders
* b079a07 Automatic translation import
* ddd5a3b Automatic translation import
* b616733 Add missing import
* e2e52db Add an ActionBar to the mail app's PreferenceActivity.
* 2925ab7 Automatic translation import
* b4a38f6 Automatic translation import
* 14ae766 Automatic translation import
* 5f0f584 Automatic translation import
* b615844 Automatic translation import
* 7b61a5c Automatic translation import
* 4936ed1 Automatic translation import
* a28df93 Automatic translation import
* eba863c Don't assume that a string isn't empty
* b75b757 Automatic translation import
* 23ba3af Automatic translation import
* cc30e79 Automatic translation import
* e5946ec Automatic translation import
* 954961d Automatic translation import
* 8df1b93 Automatic translation import
* c46b1fe Remove obsolete theme.
* a66dfc7 Automatic translation import
* 18e52d0 Automatic translation import
* 03ebf36 email: linkify phone numbers
* 5e21d33 Automatic translation import
* f2bc004 email: do not close the input attachment buffer in Conversion#parseBodyFields
* 8c100ab Automatic translation import
* 572fb64 Automatic translation import
* 24a4728 unified-email: custom notification lights
* 8d29e73 Automatic translation import
* 37bfa59 email: linkify urls in plain text emails
* c39e1b7 Automatic translation import
* 33b7897 Automatic translation import
* 3bd80b2 unified-email: respect swipe user setting
* 9a9c3d0 unified-email: check notification support prior to create notification objects
* 59b723d email: fix recents's suggested contacts query
* 7fe709b email: fix back button
* c3c9422 Automatic translation import
* b57a3c3 Improve strings
* 855f85a UnifiedEmail: Increase max attachment size to 25MB
* c3039d1 UnifiedEmail: Fix build
* ebbe98a unified email: prefer account display name to sender name
* f9de54b unified email: suggested contacts
* 13bc2c1 Automatic translation import
* 457354c Automatic translation import
* 0545f76 Automatic translation import
* 5fc81a4 UnifiedEmail : Set subject before setFolders
* 4892c31 Update the notification icons for Lollipop
* 188ce67 UnifiedEmail:Occurred "com.android.email" force close 5 times at java.lang.RuntimeException: Unable to start

####packages/services/Telephony/
* 5f354dd Revert "TeleService: Switch telephony-ext to a static library"
* 3115f0c Telephony: reload CarrierConfig based on changes to build display version

####system/bt/
* c707d6a Do not set uid_set to NULL in RFCOMM layer

####system/core/
* e6386cc Use __ with attribute __noreturn__ to avoid colliding with noreturn.
* 359e1c1 libcutils: Fix thread ID on macOS

####vendor/cm/
* d823ca2 sepolicy: Fix adbsecure_prop denials
* 2bdb18f repopick: fix indentation derp
* f29fa7f Telephony(MSIM): Add telephony-ext to boot jar path and PRODUCT_PACKAGES
* 6a37828 cm: Add missing bits from system-ccache commit
* 3952f6c Import CM build additions

####vendor/cmsdk/
* 5d08519 cmsdk: Add owner constraint for preferences

####CRDroid Android Nougat source changes of 09-26-2016 End.

09-25-2016
====================

####CRDroid Android Nougat source changes of 09-25-2016:

####frameworks/opt/net/wifi/
* ed7cf3f Merge "Wi-Fi : Abort setWifiEnabled if WifiController not ready" into wlan-aosp.lnx.2.0-dev

####packages/apps/LockClock/
* 9599f79 Automatic translation import

####packages/providers/WeatherProvider/
* 34d9c3e Automatic translation import

####packages/services/WeatherService/
* 8859ec3 Automatic translation import

####vendor/cmsdk/
* 2f32195 Automatic translation import

####CRDroid Android Nougat source changes of 09-25-2016 End.

09-24-2016
====================

####CRDroid Android Nougat source changes of 09-24-2016:

####build/kati/
* 914ab1e kati: Silence FindEmulator

####device/qcom/sepolicy/
* 7db37e8 common: Add SELinux policy for Android N fastmmi
* 8aee311 sepolicy: add permissions for i2c-6 device
* a4d03d9 sepolicy: restore persist-time file

####external/ffmpeg/
* 73b644c lavf/utils: Avoid an overflow for huge negative durations.

####frameworks/av/
* 308e175 Merge "Add bound checks to utf16_to_utf8"
* 57289e1 libstagefright: Call encoder release first
* 2d5bd30 Add bound checks to utf16_to_utf8

####frameworks/base/
* f5eb977 Merge "Add bound checks to utf16_to_utf8"
* 002ece9 Merge "Fix time and ringtone issue of power off alarm"
* b28588c Merge "SystemUI: Fix SystemUI Force Close"
* 2943f02 DNM:SystemUI: System UI force close when switch font size
* 7fe1916 SystemUI: Fix SystemUI Force Close
* fcc60a9 Fix time and ringtone issue of power off alarm
* d4dc530 Add bound checks to utf16_to_utf8
* e6eb541 Merge "Wifi: Make maximum selective channel scans and interval configurable"
* e8ec8c6 Merge "SystemUI: Fix SystemUI Force Close"
* c4eecb6 Merge "tImpl : Avert different threads changes per view."
* dfe17771 Promotion of android-framework.lnx.2.0-00010.

####frameworks/native/
* dd60ee4 Add bound checks to utf16_to_utf8
* 1fc09b2 Promotion of android-framework.lnx.2.0-00010.

####packages/apps/Contacts/
* 79df9f5 Merge "Contacts: Check the state of writing system settings permission."

####system/core/
* d317697 libutils/Unicode.cpp: Correct length computation and add checks for utf16->utf8
* 4288543 Promotion of android-framework.lnx.2.0-00010.
* ee829c3 Merge "init: Don't launch class main in ffbm"

####CRDroid Android Nougat source changes of 09-24-2016 End.

09-23-2016
====================

####CRDroid Android Nougat source changes of 09-23-2016:

####android/
* 3dee3e3 Add google/contexthub

####device/qcom/sepolicy/
* 01e74c0 Sepolicy: Allow mediaserver to access media_settings_xml_prop

####external/koush/ion/
* 0162b5c Merge pull request #670 from jlhonora/master

####external/toybox/
* a31c4a3 Add missing liblog dependency

####external/wpa_supplicant_8/
* a0be99e mesh: Allow 160 MHz channel to be configured

####frameworks/av/
* 0aeb948 Merge "libstagefright: Call encoder release first"

####frameworks/base/
* bc8954a systemui: Disable the charging animation
* 721cdf7 perf: Add boostage
* f5f0e48 bootanimation: add multithreaded decode
* 428aa02 bootanimation: performance/speedup enhancements
* 98807e3 BootAnimation: Play boot/shutdown animation and music
* 50032a4 Merge "Support for configuring captive portal detection enabled by user"
* d38fc8c Wifi: Make maximum selective channel scans and interval configurable
* c47452e SystemUI: Fix SystemUI Force Close

####frameworks/opt/net/wifi/
* 4063724 Promotion of wlan-aosp.lnx.2.0-00006.

####packages/apps/Contacts/
* a1d3fbe Promotion of android_ui.lnx.2.1-00011.

####packages/apps/DeskClock/
* 226659b Promotion of android_ui.lnx.2.1-00011.

####packages/apps/Dialer/
* 0ecb265 Promotion of atel.lnx.2.0-00016.
* 042df33 InCallUI: Break qti-telephony-framework dependency

####packages/apps/Email/
* b20046e Merge "Update alice mail icon"

####packages/providers/ContactsProvider/
* 0d5e9f4 Promotion of android_ui.lnx.2.1-00011.

####packages/services/Telecomm/
* 163c687 Telecom: Break qti-telephony-framework dependency

####packages/services/Telephony/
* 5cda28a Fix phone force close due InCallScreen is not found

####system/bt/
* 73cd808 Promotion of bt.lnx.2.1-00014.
* c7963d0 BT: Changing l2cap sock mutex lock type to static.
* 64b7cde BT: Serialize stack shutdown, state change callback and cleanup
* 843a319 GAP: Host sending two sdp req during legacy pairing

####vendor/cm/
* 61536d4 cm: Minor config reorganization

####CRDroid Android Nougat source changes of 09-23-2016 End.

09-22-2016
====================

####CRDroid Android Nougat source changes of 09-22-2016:

####build/
* 1b20122 NDE63N
* dd6ed94 Clean up vendor image handling - DO NOT MERGE

####device/qcom/sepolicy/
* 323c7e2 Promotion of sepolicy.lnx.2.0-00038.
* 46d0764 Merge bd14aa20396870842e312ec60199e30793550f23 on remote branch

####external/wpa_supplicant_8/
* cb77220 Merge db81de1eb825b24b725f1fc42deca90209aa5686 on remote branch

####frameworks/av/
* 88949a0 Merge bc328067c956f14af6a365256759a0325a5630c8 on remote branch

####frameworks/base/
* e68f1b1 Merge "IMS: Query IMS type calls as well for last outgoing call"
* 6ff025e Merge "DocumentsUI: Fix FC AssertionError"
* 3a34196 Merge "Fix quick settings cellular tile update issue"
* 7c79a49 Merge 9e56490378491dc93d139b446785256cf3d07b70 on remote branch
* ef2342c Continue if package is not in system
* 09308ed Rematch wifi networks when the avoid bad wifi setting changes.
* 696aa77 Add debug output for bad wifi avoidance restrictions.
* 1571c02 Support "don't ask again" in the avoid bad wifi dialog.
* cc6404f Support for configuring captive portal detection enabled by user

####frameworks/native/
* 0f9e31a Merge 52e03defb53f670ab331a481caf9b0f289b54240 on remote branch

####frameworks/opt/net/wifi/
* ff11b78 Merge ceb66cc425e2e363858b605e33d349c794b8df1a on remote branch
* e8a4cfb WifiStateMachine: Switch to ACTION_LOCKED_BOOT_COMPLETED

####frameworks/opt/telephony/
* 8f98606 Merge b22e03995ff0bc15344f55ea8c2fe9fd0eec6fa0 on remote branch
* b7f55af Add stub of avoidUnvalidated() to ConnectivityServiceMock.

####hardware/qcom/bt-caf/
* 2c79865 Merge 4b5b2c3ba221bf9b8828c3370e7443f061c596a8 on remote branch

####hardware/qcom/wlan-caf/
* 96666f0 Merge 4c51ec65fa03ab594c0dee10f73ccc200d95205d on remote branch
* 2fb339e wcnss_service: support dynamic replacement for wlan_nv.bin

####libcore/
* 882aa60 CipherTest: in ASN1 encoding for GCM, no value for tag size means 12

####packages/apps/Bluetooth/
* 7a63c50 Merge 5af57b88098fab04daa910067ddd80dbd50b4895 on remote branch

####packages/apps/CarrierConfig/
* b43c1d9 Merge 7d4a16c0dec1512c259490f8958f8da4c0ca4711 on remote branch

####packages/apps/Contacts/
* 8525d9d Merge 81e450c558a942613bfc0e1e814cf228fb398762 on remote branch
* 8a99ff6 Fix delete call log screen force close in split mode

####packages/apps/ContactsCommon/
* 2cfc801 Merge 7f1a9a073da41abbd1894003a41252b66a740cbb on remote branch

####packages/apps/DeskClock/
* a537fe8 Merge 335a32dcc3227bd5aa7a92a35e0a8a12be9d3a59 on remote branch

####packages/apps/Dialer/
* 0738997 Merge "IMS-VT: Handle InCallActivity destroy when low battery dialog is showing" into atel.lnx.2.0-dev
* 6eb0b60 Merge 68a594cb4507e341e5ba526929c64f22e3a67f71 on remote branch
* 407a894 Remove SIP dial icon in dialer for some carriers

####packages/apps/Email/
* d97d7b8 Merge 48a10cd853c6ea554694ca155bca07cbd1f8c15a on remote branch

####packages/apps/Exchange/
* 60bd5f8 Merge b5d4d626e65956076b237cbc8fa62a3663e0b6c3 on remote branch

####packages/apps/Settings/
* d731668 Merge 0958a78753c47944d1e9f3b401d247361347ddc7 on remote branch
* 08c1b19 Add a "Don't ask again" checkbox to the avoid bad wifi dialog.
* c973c55 Bad Wi-Fi: Change strings to carrier specs
* 319f0e0 Import translations. DO NOT MERGE
* 9176afd Import translations. DO NOT MERGE

####packages/apps/UnifiedEmail/
* 88c2acd Merge 03971025a6a4419e6b96dafd714871d83453a659 on remote branch

####packages/providers/ContactsProvider/
* 051a8c8 Merge 63e0484450eb8287bc7f52e2203a4de7e3f4ad12 on remote branch

####packages/providers/MediaProvider/
* 68a69d8 Merge 7b10f2d1b113d0bcb91c20a00c3cec5978e48b26 on remote branch

####packages/providers/TelephonyProvider/
* a79302c Merge a72c7ae3bb0687bd3a7552b2812123c5bedf6cf9 on remote branch

####packages/services/Telecomm/
* a82c1e1 Merge f6ee9e74b7e41a04219bcdc9fefb647cd20f4b57 on remote branch

####packages/services/Telephony/
* 2082d49 Merge 1a596df4462c23c3c66bc8f06f29c38b0c5b8702 on remote branch

####system/bt/
* aedab69 Merge 5a0ac00f886e075518eab9f0aec50aa61661b4d4 on remote branch

####system/core/
* fc9b7b5 Merge acd1876a1e313632d7554585c314552c2d809848 on remote branch
* 75a38b8 Use BOARD_USES_VENDORIMAGE to detect vendor image presence - DO NOT MERGE

####system/netd/
* 19e557d Merge a74f842579f28bb7fe36a86f203c86e4667d5fe8 on remote branch

####system/vold/
* 2f3f1f2 Merge 31ba6d52253561e213a436ec813a48cdaebc8bf6 on remote branch

####vendor/codeaurora/telephony/
* 2d7cb8e Merge 3e49e5fde656e1b52facdd9f0f06e2f35dcf4e14 on remote branch

####CRDroid Android Nougat source changes of 09-22-2016 End.

09-21-2016
====================

####Device specific Changes of 09-21-2016 Start:

####Vendor/Quark/
* f27cdb5 Quark: Up turbotoast remove wrongly added .gitignore hidden file from a bad copy and past Signed-off-by: bhb27 <fglfgl27@gmail.com>

####Device specific Changes of 09-21-2016 End.

***

####CRDroid Android Nougat source changes of 09-21-2016:

####build/kati/
* a807d05 Revert "Don't ignore all date/echo commands"
* af9262f Merge github.com:google/kati into HEAD

####device/qcom/sepolicy/
* 10408aa common: Remove the references to misc_device
* d03e52e selinux: restorecon interactive sysfs files before use
* bb30199 Merge "sepolicy: allow init script to read GPU frequencies sysfs node"
* 4bc7a4b Merge "sepolicy: Update rmt_storage and rfs_access"

####external/wpa_supplicant_8/
* 70ba2e0 Promotion of wlan-aosp-service.lnx.2.0-00006.

####frameworks/av/
* 0571b38 mediacodec: minijail: Enable exporting of policy files

####frameworks/base/
* 5b033c2 Keyguard: Hide emergency button in OOS
* 1a17af7 Fix quick settings cellular tile update issue
* 263b211 Merge "Fix time and ringtone issue of power off alarm"
* 718b9b0 DocumentsUI: Fix FC AssertionError

####frameworks/opt/net/wifi/
* 115c225 Merge "Wifi: Add null check when logging ClientInfo" into wlan-aosp.lnx.2.0-dev

####frameworks/opt/telephony/
* 8048c4a Revert "RIL: Squash changes to default SIM handling"
* 48b6b02 Reserve orignal dial string for CDMA

####hardware/qcom/bt-caf/
* 98a63b9 Promotion of bt.lnx.2.1-00013.

####packages/apps/Bluetooth/
* 950bc4a MAP: Fix following for MAP Email GETMessage:
* dac38b9 Promotion of bt.lnx.2.1-00013.

####packages/apps/Contacts/
* 28d25e5 Contacts: Check the state of writing system settings permission.

####packages/apps/ContactsCommon/
* ba50337 ContactsCommon: Dialer force close

####packages/apps/Dialer/
* 5128edd IMS-VT: Handle InCallActivity destroy when low battery dialog is showing

####packages/apps/Exchange/
* a8c5da7 Failure in testAllSystemAppsUsingRuntimePermissionsTargetMncAndAboveSdk

####packages/apps/Settings/
* c79fddd Don't crash while entering in DevelopmentSettings

####packages/providers/ContactsProvider/
* e4a89f1 Add protection,avoid null pointer

####system/bt/
* 2c2dcd3 aptXHD codec support
* 12b8e57 Fixes for Errors reported by Static Analysis Tool.
* 2e980ce Promotion of bt.lnx.2.1-00013.
* 08a5ae9 SDP: Crash in sdp due to invalid length

####CRDroid Android Nougat source changes of 09-21-2016 End.

09-20-2016
====================

####CRDroid Android Nougat source changes of 09-20-2016:

####build/
* 7f08016 Revert "envsetup: Always look up JAVA_HOME path"

####build/kati/
* 5e45e97 Merge pull request #92 from danw/asan_workaround
* 5131f84 Workaround lifetime problem identified by ASAN
* 2ef045a Merge pull request #94 from danw/date_echo_no_ignore
* 1abedff Stop using .PHONY as a build target in phony.mk
* fc689ae Merge pull request #93 from danw/ninja_special_targets
* fa58b6f Merge pull request #91 from danw/regen_debug
* 6d3dd63 Merge pull request #90 from danw/unused_parameter_warning

####device/qcom/sepolicy/
* 2064239 Merge "common: Add SELinux policy for Android N fastmmi"

####frameworks/av/
* 1db7192 libstagefright: Call encoder release first

####frameworks/base/
* 6926886 Fix reboot dialog messages
* 12c34fa Merge "BT: Limiting the thread lock to critical part of state update"
* 42b8594 core: Remove QCOM BoostFramework and ActivityTrigger
* 6b80baf SystemUI: use new visualizer from Eleven
* 8063e59 Increase brightness faster if ambient light is brightening quickly.
* 5166648 audio: Don't play sound effects if stream is muted
* acafcf6 GlobalActions: Set the initial status of airplane mode toggle
* c04168a tImpl : Avert different threads changes per view.

####frameworks/opt/telephony/
* 04824aa RIL: Squash changes to default SIM handling
* 6c903c0 Revert "Config to display 14 digit IMEI(Ignore Check Digit)"

####hardware/qcom/bt-caf/
* 9d72373 Avoid recursive locking in ssr_cleanup function.

####packages/apps/Bluetooth/
* 9227c59 OPP: Calculate file size if not provided.
* cb9e255 Merge changes I2503f5c6,I4c5924bd into bt.lnx.2.1-dev

####packages/apps/CMParts/
* 876ba72 CMParts: Fix clock style, battery status style and battery percentage
* ee83354 cmparts: Add protected apps linkage
* f096465 cmparts: Cleanup

####packages/apps/Contacts/
* b455173 Merge "Fix FC when add group as reciepients"
* cf785d3 Merge "Fix group member refresh double problem"
* 70058d6 Fix group member refresh double problem

####packages/apps/DeskClock/
* 2a34f5e Remove alarm boot check when alarm time is after current time

####packages/apps/Dialer/
* 8f8a268 Revert "Dialer: Display 14 digit IMEI(Ignore Check Digit)"

####packages/apps/Settings/
* 72c8355 Re-Implementation of Protected App Settings
* 882c5b4 settings: Add lockscreen visualizer toggle

####packages/services/Telecomm/
* ead0de2 Telecomm: Squash changes to default SIM handling

####packages/services/Telephony/
* 87b0e83 Telephony: Break qti-telephony-framework dependency

####system/bt/
* 87af7f3 Merge "For false A2DPSuspend only change A2DP state to standy" into bt.lnx.2.1-dev

####vendor/cm/
* 0525ff2 sepolicy: Fix a few denials

####CRDroid Android Nougat source changes of 09-20-2016 End.

09-19-2016
====================

####Device specific Changes of 09-19-2016 Start:

####Device/Quark/
* fd85de4 Quark: init inprove my if's

####Device specific Changes of 09-19-2016 End.

***

####CRDroid Android Nougat source changes of 09-19-2016:

####android/
* 0b688a7 default.xml: Add arm-eabi-4.8 toolchains

####bootable/recovery/
* 87f0e57 sr: Fix all the graphics issues

####build/
* 9d59c59 envsetup: Always look up JAVA_HOME path
* 3c8f614 Revert "main: Use date -d on OSX"

####build/kati/
* 40e5a3d Don't ignore all date/echo commands
* cac3d5a ninja: Don't emit special targets (.*)
* f6486ce Add --regen_debug
* f2b88a5 Fix unused parameter warning for !SSE4.2

####device/qcom/sepolicy/
* 0f2093f sepolicy: Update rmt_storage and rfs_access
* 34d2f3d voiceprint: update configuration to address permission issue
* 091a8c0 Merge "sepolicy: Add rule to have permissions to cache recovery file"

####frameworks/av/
* 6231590 stagefright: Disable spammy debugging

####frameworks/base/
* 8f20552 SystemUI: Fix NPE when setting network name
* d796f08 framework: move device key handler logic, fix gesture camera launch
* 6b44c0c SystemUI: Lockscreen shortcut customization
* b6c5ddb SystemUI: Use AndroidManifest_cm.xml
* 17fc027 lights: Really make sure the lights are out
* ff6aba0 SystemUI: Enable TunerActivity
* e52fbe4 IMS: Query IMS type calls as well for last outgoing call
* 2d566c3 Fix time and ringtone issue of power off alarm
* 51b1a57 Fix build on MacOS due to use of deprecated APIs using Xcode 8
* 443ac70 Revert "Telephony: Update cdma_chocies and world_phone config values."
* c04f29a Allow adjusting screen density to smaller sizes.

####frameworks/native/
* 9913d23 SF: Rename persist.panel.mountflip to ro.panel.mountflip

####frameworks/opt/net/wifi/
* 67d59a8 Wi-Fi : Abort setWifiEnabled if WifiController not ready

####frameworks/opt/telephony/
* b22e039 Promotion of atel.lnx.2.0-00015.
* 40ab531 RIL: Make RIL subclassable
* bb37f34 RIL: Squash support for mQANElements
* ede5699 RIL: Squash support for old RIL

####hardware/qcom/bt/
* dc148b9 bt: Fix ANT support for MSM8992/4

####hardware/qcom/display/
* 474ccca msm8084: include  kernel headers

####packages/apps/Bluetooth/
* 407eaad Bluetooth: Send the state change before cleanup

####packages/apps/CarrierConfig/
* 7d4a16c Promotion of android_ui.lnx.2.1-00009.

####packages/apps/Contacts/
* 375f020 Fix FC when rotate in group edit screen
* 81e450c Promotion of android_ui.lnx.2.1-00009.

####packages/apps/DeskClock/
* 335a32d Promotion of android_ui.lnx.2.1-00009.

####packages/apps/Dialer/
* 68a594c Promotion of atel.lnx.2.0-00015.
* 2fa3a54 IMS-VT: Validate phone number for a Video call

####packages/apps/Email/
* 1bee582 Add accounts
* 48a10cd Promotion of android_ui.lnx.2.1-00009.

####packages/apps/Exchange/
* b5d4d62 Promotion of android_ui.lnx.2.1-00009.

####packages/apps/Settings/
* e4efe19 Settings: Add option to scramble pin layout when unlocking (1/2).
* ade5a53 settings: Add advanced reboot switch
* d4068ea Settings : Add lockscreen shortcuts
* 7f698fd settings: Apply constraints for lights preferences
* 6151612 apn: Update the add actionbar icon
* b208759 Use correct icon for sim card
* 84a44d2 Revert "Settings: Display 14 digit IMEI(Ignore Check Digit)"
* 0958a78 Promotion of android_ui.lnx.2.1-00009.
* 3a6c509 Fix AIOOBE with root access disabled.
* 48afc16 Settings: Show only one tab on PrivacyGuard direct access
* 91ec38a Settings: Root appops access in developer settings
* 5a812b0 Settings: Apps started on boot shortcut in memory settings
* a5e1473 Fix NPE when starting fingerprint enrollment.

####packages/providers/MediaProvider/
* 7b10f2d Promotion of android_ui.lnx.2.1-00009.

####packages/services/Telecomm/
* f6ee9e7 Promotion of atel.lnx.2.0-00015.

####packages/services/Telephony/
* 1a596df Promotion of atel.lnx.2.0-00015.

####system/bt/
* 6932707 Update Interop datatbase to prevent preferred conn updates
* d2ce922 Bluetooth: Set alarm's queue to NULL on alarm expired

####system/core/
* 1f26456 init: Fire a trigger when a class is started/stopped

####vendor/cm/
* bb35813 Gello artifact v37

####vendor/cmsdk/
* 2d61e0c cmsdk: Add constraints and behaviors for our preferences

####vendor/codeaurora/telephony/
* 3e49e5f Promotion of atel.lnx.2.0-00015.

####CRDroid Android Nougat source changes of 09-19-2016 End.

09-18-2016
====================

####Device specific Changes of 09-18-2016 Start:

####Device/Quark/
* d52ea90 Quark: try to resolve all the problem of XT1254

####Vendor/Quark/
* b90657c Revert "Quark: Update blobs from Shamu MOB31E"

####Device specific Changes of 09-18-2016 End.

***

####CRDroid Android Nougat source changes of 09-18-2016:

####build/
* ba48cf3 kernel: default to gcc 4.9; auto-set prefix based on TARGET_ARCH

####frameworks/base/
* a3508c6 storage: Do not notify for volumes on non-removable disks

####packages/apps/Email/
* f3ac77a Update alice mail icon

####system/sepolicy/
* f037446 Allow appdomain to read/write files in sdcard_posix

####vendor/cm/
* 314a2bc sepolicy: Allow vold to `getattr` on mkfs_exec

####CRDroid Android Nougat source changes of 09-18-2016 End.

09-17-2016
====================

####CRDroid Android Nougat source changes of 09-17-2016:

####frameworks/base/
* 69e16db Fix mounting of non-FAT formatted SD cards (1/2)

####frameworks/opt/telephony/
* 9a1c590 Merge "MSIM: Fix to update display name in subinfo record" into atel.lnx.2.0-dev
* 936b18f MSIM: Fix to update display name in subinfo record
* ce6117e Fix data call retry issue on non dds sub

####packages/apps/AudioFX/
* c9c8116 AudioFX: Fix possible NPE

####packages/apps/CMParts/
* 67aff49 cmparts: livedisplay: Fix missing color profile strings

####packages/apps/Dialer/
* 3698a10 Merge "Fix active call InCallUI buttons highlight when EM call disconnects" into atel.lnx.2.0-dev
* bc783c8 Fix active call InCallUI buttons highlight when EM call disconnects

####packages/apps/Settings/
* 0efc6a1 storage: Do not allow eject for volumes on non-removable disks
* 853a524 Merge "Settings: Make APN of CT can be edited in default mode"

####packages/providers/MediaProvider/
* bc685bb Fix mounting of non-FAT formatted SD cards (2/2)

####packages/services/Telephony/
* b8b7748 Merge "Fix to displayed correct sub on UI" into atel.lnx.2.0-dev
* 4e16b7e Merge "TeleService: Fix FC when rotating device and spliting screen" into atel.lnx.2.0-dev

####system/core/
* 02eb518 Revert "init : start time_daemon when trigger_restart_min_framework"

####system/sepolicy/
* f658a21 sepolicy: allow vold to mount ext4 sdcard

####system/vold/
* 5b64e26 Revert "vold: mount non-primary fuse locations with the multiuser and full write flags"

####CRDroid Android Nougat source changes of 09-17-2016 End.

09-16-2016
====================

####CRDroid Android Nougat source changes of 09-16-2016:

####build/
* faebb90 NDE63M

####external/wpa_supplicant_8/
* be72c3e Report connection timeouts in CTRL-EVENT-ASSOC-REJECT
* d4480e1 Merge changes I6aae38db,I187044eb into wlan-aosp-service.lnx.2.0-dev
* 40bb04b Merge "QCA vendor subcommand for LL_STATS extension" into wlan-aosp-service.lnx.2.0-dev
* 49eaf7a Merge changes I0b4cc7b8,I0335bff2 into wlan-aosp-service.lnx.2.0-dev

####frameworks/av/
* e4b1f31 Merge "audioflinger: don't call flush/resume if track is removed" into av-aosp.lnx.2.0-dev

####frameworks/base/
* 8e64c01 Update the avoid bad wifi settings on the handler thread.
* faaf4dd Disable network switching toasts on Verizon.
* 5ac8336 Unit tests for avoid bad wifi networks setting.
* 44b8539 Support displaying a dialog when wifi becomes unvalidated.
* b66dd29 Support ignoring penalty for bad wifi networks
* ed16395 Explicitly pass old score to updateCapabilities

####frameworks/opt/telephony/
* ae0f340 Merge "Do not tear down IMS PDN during data stall recovery." into atel.lnx.2.0-dev
* e261164 Merge "IMS: Service class voice should not be filled by default" into atel.lnx.2.0-dev

####packages/apps/Camera2/
* 832a493 Don't attempt to convert degree to orientation enum twice

####packages/apps/Dialer/
* 775eaeb Dialer:phone interface has highlight when receive a BT request

####packages/apps/Settings/
* 3ecb2c8 Add a "Cellular data fallback" pref.
* aeecc29 Fix unintended modification of the NO_INTERNET dialog.
* bd33c26 Support displaying a dialog when Wi-Fi loses Internet access.

####packages/services/Telecomm/
* 0978559 Emergency call support using power key.

####packages/services/Telephony/
* 41e69c2 Merge "Skip reading the CLIR over Ut" into atel.lnx.2.0-dev
* 86024b9 TeleService: Fix FC when rotating device and spliting screen
* cb84e71 Fix to displayed correct sub on UI

####system/bt/
* 79f4e57 Bluetooth: Add AAC codec Support in Split-a2dp mode

####system/core/
* 7697f85 init: Don't crash the system due to an invalid mkdir argument

####system/sepolicy/
* cb66247 domain: Restore original neverallow rules for shipping builds
* dc53746 sepolicy: New type sdcard_posix for labeled filesystems

####CRDroid Android Nougat source changes of 09-16-2016 End.

09-15-2016
====================

####Device specific Changes of 09-15-2016 Start:

####Device/Quark/
* 1f6ab14 Quark: Overlays Init Volte related
* 522e9ae Quark: Board config add some opt

####Kernel/Quark/
* c5850d8 net: ipc_router: Bind only a client port as control port IPC Router binds any port as a control port and moves it from the client port list to control port list. Misbehaving clients can exploit this incorrect behavior.

####Device specific Changes of 09-15-2016 End.

***

####CRDroid Android Nougat source changes of 09-15-2016:

####device/qcom/sepolicy/
* bd14aa2 Promotion of sepolicy.lnx.2.0-00034.

####external/toybox/
* d716ba6 Merge remote-tracking branch 'toybox/master' into HEAD

####external/wpa_supplicant_8/
* db81de1 Promotion of wlan-aosp-service.lnx.2.0-00005.

####frameworks/base/
* 9e56490 Promotion of android-framework.lnx.2.0-00009.
* 43ff3982 Display data RAT icon along with 'R' symbol

####frameworks/native/
* 52e03de Promotion of android-framework.lnx.2.0-00009.

####frameworks/opt/net/wifi/
* e1bbeb5 sap: validate country code while turning on SAP

####frameworks/opt/telephony/
* 51ca528 PhoneFactory: fix creating a cdma phone type
* 569e502 Do not tear down IMS PDN during data stall recovery.

####hardware/qcom/audio-caf/msm8974/
* 4da80e1 audio: set voice call volume step by property

####hardware/qcom/fm/
* e87f264 FM: Remove FM transmitter functionality

####packages/apps/Bluetooth/
* 5af57b8 Promotion of bt.lnx.2.1-00012.
* ad279dd OPP : Remove un-supported formats from SDP
* 96a55ef Bluetooth: Disable NON-AOSP BT DATA Features
* 21e4fef SAP: Close RFCOMM connection immediately if access is denied.

####packages/apps/Dialer/
* ad993e1 InCallUI: Config to control call record feature

####system/bt/
* 5a0ac00 Promotion of bt.lnx.2.1-00012.
* 4f46530 Bluetooth: Handle sink cleanup gracefully
* 12008bd Merge "Split A2p: Fix for stream failure in remote initiated connection" into bt.lnx.2.1-dev
* 27c438f Merge "GAP: Accept incoming connection as slave" into bt.lnx.2.1-dev
* 1ec2479 Merge "BT: Updating bt_config on local adapter property change" into bt.lnx.2.1-dev
* bbcbf02 Merge "Enbale Audio track for user builds" into bt.lnx.2.1-dev

####system/core/
* acd1876 Promotion of android-framework.lnx.2.0-00009.

####system/vold/
* 31ba6d5 Promotion of android-framework.lnx.2.0-00009.

####vendor/cmsdk/
* 06aec1f themes: Relabel theme dir after creation

####CRDroid Android Nougat source changes of 09-15-2016 End.

09-14-2016
====================

####Device specific Changes of 09-14-2016 Start:

####Kernel/Quark/
* c2c1a29 defconfig dis *NF_TARGET_REJECT_SKERR security Signed-off-by: bhb27 <fglfgl27@gmail.com>
* 6f99942 ashmem: fix CVE-2016-5340
* 80cab36 Linux 3.10.103
* 31ae476 spi: spi-xilinx: cleanup a check in xilinx_spi_txrx_bufs()
* d374dda stb6100: fix buffer length check in stb6100_write_reg_range()
* 3797169 isdn: hfcpci_softirq: get func return to suppress compiler warning
* ef8d739 net: rfkill: Do not ignore errors from regulator_enable()
* d1489a7 ALSA: oxygen: Fix logical-not-parentheses warning
* af37be0 HID: hid-input: Add parentheses to quell gcc warning
* 2c1b03e squash mm: Export migrate_page_... : also make it non-static
* 50e4f55 be2iscsi: Fix bogus WARN_ON length check
* 35f8200 module: Invalidate signatures on force-loaded modules
* d05f80f dm flakey: error READ bios during the down_interval
* 2b721d7 ubi: Fix race condition between ubi device creation and udev
* d6e601b ubi: Make volume resize power cut aware
* d4757da metag: Fix __cmpxchg_u32 asm constraint for CMP
* b96d53b ftrace/recordmcount: Work around for addition of metag magic but not relocations
* 490e59f balloon: check the number of available pages in leak balloon
* 7e01632 netlabel: add address family checks to netlbl_{sock,req}_delattr()
* e62f529 cifs: Check for existing directory when opening file with O_CREAT
* eb43d8d Bluetooth: Fix l2cap_sock_setsockopt() with optname BT_RCVMTU
* fae4270 s5p-mfc: Add release callback for memory region devs
* 374262c s5p-mfc: Set device name for reserved memory region devs
* 1a8b3ed hp-wmi: Fix wifi cannot be hard-unblocked
* 5ea7a0c gpio: pca953x: Fix NBANK calculation for PCA9536
* 8c9ae64 net/irda: fix NULL pointer dereference on memory allocation failure
* 742cbd3 fuse: fix wrong assignment of ->flags in fuse_send_init()
* 49becf3 block: fix use-after-free in seq file
* 671e584 scsi_lib: correctly retry failed zero length REQ_TYPE_FS commands
* c2033b1 KEYS: 64-bit MIPS needs to use compat_sys_keyctl for 32-bit userspace
* 3e67c0d x86/mm: Improve switch_mm() barrier comments
* fa3a7e8 sctp: Prevent soft lockup when sctp_accept() is called during a timeout event
* 29b8639 net: mvneta: set real interrupt per packet for tx_done
* 509c634 ipr: Clear interrupt on croc/crocodile when running with LSI
* f67d432 can: fix oops caused by wrong rtnl dellink usage
* ec29b91 can: at91_can: RX queue could get stuck at high bus load
* f3051c7 mmc: block: fix packed command header endianness
* 718585a qeth: delete napi struct when removing a qeth device
* 1ede8fa ARC: use ASL assembler mnemonic
* b872c83 ecryptfs: don't allow mmap when the lower fs doesn't support it
* 05003a5 Revert "ecryptfs: forbid opening files without mmap handler"
* 2be857d xen/pciback: Fix conf_space read/write overlap check.
* ed0e793 arc: unwind: warn only once if DW2_UNWIND is disabled
* 1b81a8e fs/nilfs2: fix potential underflow in call to crc32_le
* 60ee5db s390/seccomp: fix error return for filtered system calls
* f60b781 xen/acpi: allow xen-acpi-processor driver to load on Xen 4.7
* 10f05d1 Fix reconnect to not defer smb3 session reconnect long after socket reconnect
* ce5d78b scsi: remove scsi_end_request
* e72eb04 scsi: fix race between simultaneous decrements of ->host_failed
* a197bc6 ALSA: timer: Fix leak in events via snd_timer_user_tinterrupt
* 0480142 ALSA: timer: Fix leak in events via snd_timer_user_ccallback
* 41b4067 ALSA: timer: Fix leak in SNDRV_TIMER_IOCTL_PARAMS
* 7941f55 ALSA: ctl: Stop notification after disconnection
* 48d4db79 ALSA: au88x0: Fix calculation in vortex_wtdma_bufshift()
* 500310a3 ALSA: dummy: Fix a use-after-free at closing
* 19810fa tty/vt/keyboard: fix OOB access in do_compute_shiftstate()
* 98498f6e iio:ad7266: Fix probe deferral for vref
* 71b321d iio:ad7266: Fix broken regulator error handling
* 87ad5fa iio: accel: kxsd9: fix the usage of spi_w8r8()
* 4488660 staging: iio: accel: fix error check
* 118397a iio: Fix error handling in iio_trigger_attach_poll_func
* 42e4dd2 base: make module_create_drivers_dir race-free
* 895aa1d tracing: Handle NULL formats in hold_module_trace_bprintk_format()
* 312f4a8 kvm: Fix irq route entries exceeding KVM_MAX_IRQ_ROUTES
* 1da6453 cdc_ncm: workaround for EM7455 "silent" data interface
* 37c7e19 UBIFS: Implement ->migratepage()
* c3bedb8 mm: Export migrate_page_move_mapping and migrate_page_copy
* 2f279f6 NFS: Fix another OPEN_DOWNGRADE bug
* d546d96 x86/amd_nb: Fix boot crash on non-AMD systems
* cf6644e kprobes/x86: Clear TF bit in fault on single-stepping
* bfbf1f4 x86, build: copy ldlinux.c32 to image.iso
* 0efd509 IB/mlx4: Fix the SQ size of an RC QP
* b149490 IB/IPoIB: Don't update neigh validity for unresolved entries
* 941c3c1 IB/security: Restrict use of the write() interface
* fcdb511 IB/mlx4: Properly initialize GRH TClass and FlowLabel in AHs
* b3f2474 mac80211_hwsim: Add missing check for HWSIM_ATTR_SIGNAL
* 7abdcd2 mac80211: mesh: flush mesh paths unconditionally
* c08ed2e net: alx: Work around the DMA RX overflow issue
* 47d05a7 ipmr/ip6mr: Initialize the last assert time of mfc entries.
* 71ba902 sit: correct IP protocol used in ipip6_err
* 9c1ce8d crypto: scatterwalk - Fix test in scatterwalk_done
* 21bfa4b crypto: gcm - Filter out async ghash if necessary
* bf1b6ab crypto: ux500 - memmove the right size
* 6af7c85 fix d_walk()/non-delayed __d_free() race
* 54d3fda ecryptfs: forbid opening files without mmap handler
* c360b0b parisc: Fix pagefault crash in unaligned __get_user() call
* c59b91a arm: oabi compat: add missing access checks
* 0ac11a6 ARM: fix PTRACE_SETVFPREGS on SMP systems
* a67a266 KVM: x86: fix OOPS after invalid KVM_SET_DEBUGREGS
* 476ec8a xfs: skip stale inodes in xfs_iflush_cluster
* e915952 xfs: fix inode validity check in xfs_iflush_cluster
* c55a52f xfs: xfs_iflush_cluster fails to abort on error
* 0efcfdb dma-debug: avoid spinlock recursion when disabling dma-debug
* d2866e2 ext4: fix reference counting bug on block allocation error
* 43cfada ext4: short-cut orphan cleanup on error
* f4f6135 ext4: don't call ext4_should_journal_data() on the journal inode
* 4bb0f20 ext4: check for extents that wrap around
* c85346b ext4: verify extent header depth
* c7c6015 ext4: silence UBSAN in ext4_mb_init()
* a1dd426 ext4: address UBSAN warning in mb_find_order_for_block()
* 3bad75b ext4: fix hang when processing corrupted orphaned inode list
* 0d3bde0 drm/radeon: fix firmware info version checks
* 4baeee0 drm/radeon: Poll for both connect/disconnect on analog connectors
* 673fb66 drm/radeon: add a delay after ATPX dGPU power off
* a7a973a drm/radeon: fix asic initialization for virtualized environments
* a131212 drm/fb_helper: Fix references to dev->mode_config.num_connector
* cc79f2a drm/gma500: Fix possible out of bounds read
* 1ed23ab sunrpc: fix stripping of padded MIC tokens
* b2851af powerpc/tm: Always reclaim in start_thread() for exec() class syscalls
* 7281549 powerpc/pseries: Fix PCI config address for DDW
* 6a04869 powerpc/iommu: Remove the dependency on EEH struct in DDW mechanism
* 6248009 powerpc/pseries/eeh: Handle RTAS delay requests in configure_bridge
* 13545dd powerpc: Use privileged SPR number for MMCR2
* 18949a8 powerpc: Fix definition of SIAR and SDAR registers
* 772047a powerpc/book3s64: Fix branching to OOL handlers in relocatable kernel
* f483cdb rtlwifi: Fix logic error in enter/exit power-save mode
* 6b572ee PCI: Disable all BAR sizing for devices with non-compliant BARs
* af5a1d3 aacraid: Fix for aac_command_thread hang
* aa7d8e9 aacraid: Relinquish CPU during timeout wait
* 9bcb03e ath5k: Change led pin configuration for compaq c700 laptop
* 54ddee0 Input: xpad - validate USB endpoint count during probe
* 4a03750 Input: wacom_w8001 - w8001_MAX_LENGTH should be 13
* 3e264e3 Input: uinput - handle compat ioctl for UI_SET_PHYS
* cff6230 MIPS: KVM: Fix modular KVM under QEMU
* 15aa734 MIPS: Fix 64k page support for 32 bit kernels.
* 971143d MIPS: ath79: make bootconsole wait for both THRE and TEMT
* 47c7e46 MIPS: Fix siginfo.h to use strict posix types
* bd0aca1 MIPS: math-emu: Fix jalr emulation when rd == $0
* 6cf3cc0 MIPS: KVM: Propagate kseg0/mapped tlb fault errors
* 77bf923 MIPS: KVM: Fix gfn range check in kseg0 tlb faults
* df20619 MIPS: KVM: Add missing gfn range check
* c271cc0 MIPS: KVM: Fix mapped fault broken commpage handling
* a135dc4 tcp: consider recv buf for the initial window scale
* a47a944 tcp: record TLP and ER timer stats in v6 stats
* b67f24f tcp: make challenge acks less predictable
* fafb34d tmpfs: fix regression hang in fallocate undo
* d2818ef tmpfs: don't undo fallocate past its last page
* 35a0900 libceph: apply new_state before new_up_client on incrementals
* 7503634 HID: hiddev: validate num_values for HIDIOCGUSAGES, HIDIOCSUSAGES commands
* aa9bd5c printk: do cond_resched() between lines while outputting to consoles
* c5ea04c mm: migrate dirty page without clear_page_dirty_for_io etc
* a504be9 KEYS: potential uninitialized variable
* 30d319b cdc_ncm: do not call usbnet_link_change from cdc_ncm_bind
* 9e7d3fb pipe: limit the per-user amount of pages allocated in pipes
* 05ad5c6 x86/mm: Add barriers and document switch_mm()-vs-flush synchronization
* 17ea974 usb: renesas_usbhs: protect the CFIFOSEL setting in usbhsg_ep_enable()
* cb4893d usb: musb: Ensure rx reinit occurs for shared_fifo endpoints
* bb4b896 usb: musb: Stop bulk endpoint while queue is rotated
* 8ace85f USB: serial: option: add support for Telit LE910 PID 0x1206
* f39fe10 USB: EHCI: declare hostpc register as zero-length array
* 4cca489 USB: fix up faulty backports
* b58b214b USB: usbfs: fix potential infoleak in devio
* 0049da3 USB: fix invalid memory access in hub_activate()
* de533cb udp: properly support MSG_PEEK with truncated buffers
* 5b072b6 PCI/ACPI: Fix _OSC ordering to allow PCIe hotplug use when available
* d8762a9 signal: remove warning about using SI_TKILL in rt_[tg]sigqueueinfo
* be89ec6 perf/x86: Fix undefined shift on 32-bit kernels
* 6f7243c perf/x86: Honor the architectural performance monitoring version
* 8e6ee6e netfilter: x_tables: introduce and use xt_copy_counters_from_user
* e900175 Revert "netfilter: ensure number of counters is >0 in do_replace()"
* f91f727 netfilter: x_tables: do compat validation via translate_table
* 7f9b818 netfilter: ensure number of counters is >0 in do_replace()
* 53863af netfilter: x_tables: xt_compat_match_from_user doesn't need a retval
* f0c3e9d netfilter: ip6_tables: simplify translate_compat_table args
* cbbcee5 netfilter: ip_tables: simplify translate_compat_table args
* 9c8a6a1 netfilter: arp_tables: simplify translate_compat_table args
* 7dc9c05 netfilter: x_tables: don't reject valid target size on some architectures
* e0a7cbd netfilter: x_tables: validate all offsets and sizes in a rule
* ba47ab3 netfilter: x_tables: check for bogus target offset
* 6560bc7 netfilter: x_tables: check standard target size too
* 0e3c727 netfilter: x_tables: add compat version of xt_check_entry_offsets
* f4c5bea netfilter: x_tables: assert minimum target size
* ac57b27 netfilter: x_tables: kill check_entry helper
* ae972c0 netfilter: x_tables: add and use xt_check_entry_offsets
* 89aed65 netfilter: x_tables: don't move to non-existent next rule
* 316820e netfilter: x_tables: fix unconditional helper
* 066e90e netfilter: x_tables: make sure e->next_offset covers remaining blob size
* fa6da73 netfilter: x_tables: validate e->target_offset early
* 9e680e0 x86, asmlinkage, apm: Make APM data structure used from assembler visible
* d287d5b X.509: remove possible code fragility: enumeration values not handled
* 6bdd997 Makefile set L1 and L2 cache size, pipe DNDEBUG for faster build

####Device specific Changes of 09-14-2016 End.

***

####CRDroid Android Nougat source changes of 09-14-2016:

####android/
* 97b4ac2 Sync packages/apps/FMRadio

####build/
* fbb1abc NDE63L

####device/qcom/sepolicy/
* 8f5cc18 sepolicy: allow init script to read GPU frequencies sysfs node
* 9529c0d sepolicy: Add adsrpc permission to camera server.
* f23d031 Merge "netmgrd: Enable support for destroying TCP sockets through diag"
* 1279ca5 msm8974: remove mm-qcamerad execmod

####external/koush/ion/
* 7ddf485 Update README.md

####external/sl4a/
* ed651e7 [DO NOT MERGE ANYWHERE] Add functions for explicit control VT Settings

####external/stagefright-plugins/
* 5702514 stagefright-plugins: Improvements and updates for CM14

####external/toybox/
* 409a8e0 Fix ls -lh.

####frameworks/av/
* 44994d4 stagefright: Explicitly handle ALAC files
* 8bb8171 mediascanner: Accept .opus file extension.
* 6bdcd13 MtpServer: Fix concurrent access to mStorages
* 266c467 Screenshots info is not updated when device is plugged in MTP mode
* 5091774 MTP: Fix crash when no storages are available
* 0f8ee5e soundtrigger: fill in default extras from dsp
* 2468498 av: "ACodec: update native window crop rectangle" depends on QCOM
* 033458e av: Add support for loading audio_effects_vendor.conf
* e9e2e01 stagefright: Add deferred release option
* e6763d1 stagefright: Copy the thumbnail time
* a6816a2 audiopolicy: Set sane defaults for QC audio features
* 9ee741e nuplayer: Avoid crash when codec fails to load
* 70c7aa4 stagefright: Finish "Port AOSP fixes"
* a2299a0 StagefrightRecorder: Add support for WAVE recording
* 29697a1 stagefright: Fix some aac file cannot be played back
* 8b53ad3 libstagefright: Extended media support via FFMPEG
* bc32806 Promotion of av-aosp.lnx.2.0-00008.
* ec26dd1 Merge "audio: add support to return unreleased frames" into av-aosp.lnx.2.0-dev
* f65ac94 stagefright: Enable layered encoding for HFR
* e8f67a2 Merge "NuPlayer: drop temporal-layers to achieve smooth fast-play" into av-aosp.lnx.2.0-dev
* a42eb50 Merge "Revert "Revert "mediacodec: minijail: disable exporting policy files""" into av-aosp.lnx.2.0-dev

####frameworks/base/
* 50bf32c Change bang to x for indication of no internet
* 311db3c systemui: Fix a few issues with Tuner
* e75f01d Merge "SystemUI: Fix no emergency call button on lock screen"
* 31b41da Merge "SettingsLib: the time is wrong in battery info view."
* 3c8ce97 SystemUI : Clock position support + am/pm styles
* 7085067 systemui: Allow using tuner API for CMSettings

####frameworks/native/
* db124b0 surfaceflinger: writepid to the actual stune mount point

####frameworks/opt/telephony/
* dfa84cf Merge "Telephony: Fix RUIM app mcc/mnc issue." into atel.lnx.2.0-dev
* 72148c1 Merge "Telephony: Add support for copy SMS to RUIM card" into atel.lnx.2.0-dev
* da51b10 IMS: Service class voice should not be filled by default
* e555019 Telephony: Add support for copy SMS to RUIM card

####packages/apps/CMParts/
* 16695aa cmparts: Launch status bar icon tuner correctly
* 50c9fe6 cmparts: Status bar settings

####packages/apps/Contacts/
* 7ae908b Fix FC when add group as reciepients

####packages/apps/DeskClock/
* cffe7c0 Start alarm when boot is complete

####packages/apps/Dialer/
* 0e18eaf Using Setting provider to get WiFi call configuration instead of System properties

####packages/apps/Email/
* c806bdb stop exporting EmailAccountCacheProvider

####packages/apps/Settings/
* 30fc894 Merge "Settings: Display percentage power"
* 0229a71 Merge "Show APNs as per RAT"
* 105a9d0 Settings: Make APN of CT can be edited in default mode
* 8639b23 Revert "Restore initPulse() from CM-13.0"
* 88a0029 settings: Convert to CMPartsPreference
* 7140288 Settings: Display percentage power

####packages/apps/SoundRecorder/
* a7a4b9b do not leak broadcast receiver

####system/bt/
* 246a015 GAP: Accept incoming connection as slave

####system/core/
* 8312fb4 Merge "system/core: Replace banned strncpy with strlcpy function"

####system/vold/
* 5cc4427 vold: mount non-primary fuse locations with the multiuser and full write flags

####vendor/cm/
* b5ee377 cm: Enable stagefright-plugins
* e9c25ce cm: Update disabled components for nougat

####vendor/cmsdk/
* 9faa274 cmsdk: Add ListPreference helpers backed by CMSettings

####CRDroid Android Nougat source changes of 09-14-2016 End.

09-13-2016
====================

####CRDroid Android Nougat source changes of 09-13-2016:

####android/
* 9bfba35 cm: Update to android-7.0.0_r6

####build/
* 9f7d865 NDE63K
* 8d74e84 Merge tag 'android-7.0.0_r6' of https://android.googlesource.com/platform/build into cm-14.0

####device/qcom/sepolicy/
* d0f871f sepolicy: Add rule to have permissions to cache recovery file
* d316c27 common: Add SELinux policy for Android N fastmmi
* 109fb3b Merge "sepolicy: Adding permissions for camerasever."
* 952d395 Merge "sepolicy: Restrict diag access available to domains"
* fec07fe Merge "Sepolicy: allow ipacm to create netfilter socket"

####external/toybox/
* 6783156 Add ar archive support to file.
* 493dc57 Add -h and -L to file.

####frameworks/av/
* c6f2afc Merge changes If449d3e3,I953bea9f,I9bb8c659,I25d4cf54,I48ba34b3,I96a9c437,I70c9e332,Ifdc3e743,Iba1011e9 into av-aosp.lnx.2.0-dev
* 5a7aa31 Merge "Fix corruption via buffer overflow in mediaserver" into av-aosp.lnx.2.0-dev
* d72c631 Merge tag 'android-7.0.0_r6' of https://android.googlesource.com/platform/frameworks/av into cm-14.0
* 7b278d7 Revert "Revert "mediacodec: minijail: disable exporting policy files""
* f2dc5f0 Merge "MediaRecorderClient: Fix binder dereference while connecting to camera" into av-aosp.lnx.2.0-dev

####frameworks/base/
* 5e39740 Merge "ShutdownThread: Call into oem shutdown function"
* edbf882 Merge "Allow apps with CREATE_USERS permission to call UM.getProfiles."
* ca3f31e Merge "Bluetooth: Fix broadcast receiver leak issue"
* 50d6b01 Move keyDisabled and gamma to service
* bb6841e Allow screen unpinning on devices without navbar
* 8ac6556 systemui: fix NPE when opening now on tap
* 865b596 DeviceKeyHandler: Fix suspend gesture not working
* 6e58fd3 Merge tag 'android-7.0.0_r6' of https://android.googlesource.com/platform/frameworks/base into cm-14.0
* 45c89bd Merge "IMS: Arrange data, VoLTE icons in correct order."
* 0a7bfa5 Allow adjusting progress on touch events.
* eb52b95 systemui: Enable navbar tuner
* 5b2b5de framework: fix screenshot and rotation animation for devices with abnormal hw rotation
* 0b39cec Port over linked volumes from 12.1
* 9cc6924 dpm: Fix crash when invoked by system
* 449a60e allow forcing HighEndGfx mode
* 380490e Add missing imports after bde12cc
* efa57d8 telecomm: Fix broken javadoc
* b779065 policy: Use PathClassLoader for loading the keyhandler
* a241d43 SystemUI: fix toggling lockscreen rotation [1/3]
* f98a7ac Revert "UsbManager: Add the support of USB charging only function"
* a3815ba Revert "Emergency call button on Swipe lock Screen."
* b7142ec Add support for Samsung extended AGPS
* aea3fa7 SystemUI: add flashlight notification reminder
* 8b3ac5d Proper supplementary service notification handling (1/5).
* 44e26c7 core: Add support for more webviews
* b9920b8 core: Don't enable qualcomm location overlay by default
* 23a9a12 systemui: Add CMSettings permissions
* ead3c82 Add hotword AudioService null check
* 14e4f9b Revert "Adding back pdf_printer_media_sizes for values-zh-rCN to accomodate mediasize_default"
* 2322d5b Fix random crash in libhwui
* c038c4c core: Import some string improvements from CM 13.0
* ffdbfe2 Fix isComponentProtected calls in package manager tests
* 4559abc Align checkbox and description in permission confirmation dialog
* 428941a sensors: Create bool to select what timestamp to use
* 975256b Alarm: Support devices using timerfd without CLOCK_POWEROFF_ALARM
* f13948e Add support for QC's time_daemon
* 88d3cce PackageManager: make protected-broadcasts permission aware
* ad00cb0 Protected apps
* 8617c54 Add enabled pre-installed carrier apps
* 59f43ea SystemUI: Restrict persistent USB drive notifications to USB disks
* b9ff675 SystemUI: Add support for persistent usb drive notification.
* 7c9c8e7 appops: Privacy Guard for N
* 0b9109c telephony: Add getDefaultDataSubId for compatibility
* 642fbff Revert "framework: Add permission dialog"
* c9b5120 Guard in short-circuit evaluations for stringSplit methods.
* 26d0f1a Allow sending vendor- or device-specific commands to the camera HAL.
* 104f175 alarmmanager: Remove stacktrace spamming from poweroff alarm
* 500c4dd Framework: Fix GSM signal strength
* 30cd3ec Fix "ghost" weather display in expanded status bar
* 99877d2 Merge "Frameworks: fix living wallpaper exception when reboot"
* 6b72938 Merge "Don't start wallpaperManagerService when in power off alarm mode"
* e8d6f3a Merge "Don't remove preferred activities when in power off alarm mode"
* 1906e53 Merge "Update the customize date format"
* 52f17ee Merge "frameworks: Added listener for NETSTATS_GLOBAL_ALERT_BYTES URI"
* 2ce7d20 SystemUI: Fix no emergency call button on lock screen

####frameworks/native/
* 277832b Merge tag 'android-7.0.0_r6' of https://android.googlesource.com/platform/frameworks/native into cm-14.0

####frameworks/opt/telephony/
* 808adcd Merge tag 'android-7.0.0_r6' of https://android.googlesource.com/platform/frameworks/opt/telephony into HEAD
* 1891c0a Merge "Fix ADN query record issues" into atel.lnx.2.0-dev
* 333581d Promotion of atel.lnx.2.0-00011.

####hardware/qcom/audio/default/
* fc4cd94 hal: Ensure device_name is copied if empty
* 88ddd39 msm8960: fixes for N

####hardware/qcom/bt-caf/
* 8e9d736 Add longer delay while waiting for wcnss_filter to stop

####packages/apps/Bluetooth/
* ee8eae9 OPP: Reduce sleep time to 10 MS

####packages/apps/CMParts/
* 7cb4767 cmparts: Clean up utils classes
* c7d7dc0 cmparts: Move strings from CMSDK
* e5f7611 cmparts: Get rid of PartsCatalog
* b079861 cmparts: Fix navigation issues
* 7c30f25 cmparts: Fix privacy guard link
* 03b5650 cmparts: Profiles settings
* 3281bd6 cmparts: Add button settings
* 7789bbb cmparts: Create PartsCatalog
* 4ecd7e5 cmparts: Add LiveDisplay settings

####packages/apps/CellBroadcastReceiver/
* fa0794d Merge tag 'android-7.0.0_r6' of https://android.googlesource.com/platform/packages/apps/CellBroadcastReceiver into HEAD

####packages/apps/Contacts/
* 335db0f Merge "contacts crashed"
* c5e713b Merge "Phone will auto reboot when click message in contact when no video icon display in contact"
* 5af0e50 Fix unnecessary update command send to sim card
* e060a57 Promotion of android_ui.lnx.2.1-00007.
* 82bb2c3 contacts crashed
* cc18ade Phone will auto reboot when click message in contact when no video icon display in contact
* 89a21c5 Remove "Refresh" menu in quick contacts

####packages/apps/Dialer/
* 21c11b7 Merge "IMS-VT: Remove one directional video call support" into atel.lnx.2.0-dev
* 5461790 Merge "Dialer: Input ,(pause) or ;(wait) when long press * or #" into atel.lnx.2.0-dev
* 6b27bf1 IMS-VT: Remove one directional video call support
* 0e8b092 Merge "Dialer: add several simplized Chinese strings for Dialer" into atel.lnx.2.0-dev
* c430140 Promotion of atel.lnx.2.0-00011.

####packages/apps/OmniSwitch/
* e5cea1c OmniSwitch: unbreak build but dont fix :)

####packages/apps/Settings/
* 959b716 Merge "Settings: Occurred "com.android.settings" force close 15 times at java.lang.IllegalArgumentException: cannot apply policy to UID 1001000 at monkey test mode."
* fdd81de Merge "Settings : fix force close in monkey test"
* 0a385ea Settings: Fix settings force close in monkey test.
* d6e9d3a Settings : fix force close in monkey test
* 60a3cec Settings: Occurred "com.android.settings" force close 15 times at java.lang.IllegalArgumentException: cannot apply policy to UID 1001000 at monkey test mode.
* 64b97b1 Merge tag 'android-7.0.0_r6' of https://android.googlesource.com/platform/packages/apps/Settings into cm-14.0
* f0964bb Settings: fix ArrayIndexOutOfBoundsException exception
* be0c8eb WifiSettingsForSetupWizard: Call super in onCreateView
* bf4a973 settings: Fix viewpager tabs not showing on AppOpsSummary
* a2e6821 Promotion of android_ui.lnx.2.1-00007.

####packages/apps/UnifiedEmail/
* 0397102 Promotion of android_ui.lnx.2.1-00007.

####packages/providers/TelephonyProvider/
* a72c7ae Promotion of android_ui.lnx.2.1-00007.

####packages/services/Telecomm/
* 94cfb5f Promotion of atel.lnx.2.0-00011.

####packages/services/Telephony/
* fef1830 IMS: Handle history notification only for dialing call
* 76f0e38 Skip reading the CLIR over Ut
* f4bb1fe Promotion of atel.lnx.2.0-00011.

####system/bt/
* 0939484 For false A2DPSuspend only change A2DP state to standy
* b4ecdd3 BT: Fix up defines
* 5a234ca Fix the command timeout issue with TX idle timer
* eab07f3 l2cap: Set transport even if BLE_INCLUDED = FALSE
* 1a2f814 BT: Fix up device not turning on due to BLE command
* a0196e7 Bluetooth: fix stuttering audio
* c2c9253 bt-vendor: Fix sporadic crashes on shutdown
* 423fce8 bluetooth: Check legacy location for NV file
* 0c639ae bt: Enable Bluedroid debugging only on eng.
* d51b526 btsnoop: Enable snoop logging by default only on eng builds
* 32de4d9 Bluetooth losing HF connection to car-kit after 5 seconds
* 96dffa0 bluedroid: Disable the test interface
* 8a1950e Add I2S-PCM slave mode for SCO
* 58ac846 bluedroid: Disable BLUETOOTH_QTI_SW by default
* eb1e754 bt: Kill some logspam
* 8eed2d2 Revert "Bluetooth : Handled Cert tools new timer permissio issue"

####system/core/
* 915b236 Merge "init: Add support for slow devices"
* a8d9eca Merge "init: Fix for handling -p argument in the write command"
* f944c6a sdcard: add FUSE_STACKED_IO
* dfc284e Merge tag 'android-7.0.0_r6' of https://android.googlesource.com/platform/system/core into cm-14.0
* 0efa03d system/core: Replace banned strncpy with strlcpy function
* 9c52550 Merge "init : start time_daemon when trigger_restart_min_framework"

####system/vold/
* beb20c4 Merge "cryptfs: Fix double counting of decryption failure"
* 4a1158f cryptfs: fix issue that caused problems with forced HW encryption

####vendor/cmsdk/
* 3b6cfcc cmsdk: Move unnecessary strings out of here
* 7db76d6 cmsdk: Add CMParts API
* 683c67f cmsdk: Fix LiveDisplay
* 5dec2bb cmsdk: Fix tests for N
* ad90c58 cmsdk: Mark HOTWORD_INPUT_CHANGED as a protected broadcast

####vendor/codeaurora/telephony/
* 3cb15fe Merge "IMS-VT: Add support to read video call related config flags" into atel.lnx.2.0-dev
* 7cb5d2e Promotion of atel.lnx.2.0-00011.

####CRDroid Android Nougat source changes of 09-13-2016 End.

09-12-2016
====================

####Device specific Changes of 09-12-2016 Start:

####Device/Quark/
* c7b1ff3 Quark: root:init remove not used set ims services use post-init to disable it on non VZW devices

####Device specific Changes of 09-12-2016 End.

***

####CRDroid Android Nougat source changes of 09-12-2016:

####build/
* f2d94e7 NDE63J
* 2af2da3 NBD90Z
* c363420 NBD90Y

####device/qcom/sepolicy/
* a323ca4 Merge "sepolicy: Add DRM device node to sepolicy file_contexts list"
* 277acbb sepolicy: Restrict diag access available to domains
* 86a144a sepolicy: Adding permissions for camerasever.
* 77b0084 Sepolicy: allow ipacm to create netfilter socket
* 6cb88a9 Merge 359064175a50056e72121989c46275ebcc6b8b28 on remote branch
* 0c2dbaf sepolicy:Add oemfs ruler for carrier switch

####external/toybox/
* acd101a Merge remote-tracking branch 'toybox/master' into HEAD
* 9f42e83 Izabera pointed out that "file -" was inconsistent (calling stat on "-" but then reading from stdin if it detected a file). Fixed it so "-" always means stdin and you have to say ./- to look at a local "-".

####external/wpa_supplicant_8/
* b1df9bb Merge 44f100057998df58e805f212d038a0139e80ae46 on remote branch
* 15d640d nl80211: Use the monitor interface only without device_ap_sme support

####frameworks/av/
* dec6c25 Merge 40327423439a39f85c1a9ad1f30c75a5534ae3b4 on remote branch

####frameworks/base/
* ba07e3f Allow apps with CREATE_USERS permission to call UM.getProfiles.
* 6c3e51b Block user from setting safe boot setting via adb
* e298077 Pre-setup restrictions
* 8343c0e ShutdownThread: Call into oem shutdown function
* 81a0e13 LocationManager - Handle Shutdown for right User
* 9725a59 DO NOT MERGE ANYWHERE: ImageReader: Add discardFreeBuffers method
* 7cc51a4 Merge 46bde45c0aac58f7743af11a4feb880187fea379 on remote branch
* b3954bd Update the customize date format

####frameworks/native/
* 9b8b9a6 DO NOT MERGE ANYWHERE: BufferQueue consumers: Add discardFreeBuffer method
* 2e9a790 Merge 0746959b9cf537f6486c9f7651196410a34d1cdb on remote branch

####frameworks/opt/net/ims/
* cbc59e9 Merge e240d25cfd1fb28fc898ca80e82c633e5891f36a on remote branch

####frameworks/opt/net/wifi/
* ceb66cc Promotion of wlan-aosp.lnx.2.0-00005.
* 1bf74d0 Merge 1c94f91710dcb5ff6a063d37afdb51cdc6b1fbba on remote branch

####frameworks/opt/telephony/
* 4a17943 Telephony: Fix RUIM app mcc/mnc issue.
* 8590a94 Remove flag from intent sent from Catservice to StkApp.
* 501359a Merge 66ccd860ddcc5cedc26a387a6e57e66feef70991 on remote branch

####hardware/qcom/audio/default/
* f5d9271 audio: Hacks for sound trigger

####hardware/qcom/bt-caf/
* 4b5b2c3 Promotion of bt.lnx.2.1-00010.

####hardware/qcom/wlan-caf/
* 4c51ec6 Promotion of wlan-aosp.lnx.2.0-00005.
* ec16ff4 Merge 3a519f781abd4e5b6cff14a5c7c201252198da70 on remote branch

####hardware/ti/omap4/
* 6263c87 domx: clean up usage of USE_TI_LIBION
* fe1b5d9 camera: call camera CFLAGS should use CAMERAHAL_CFLAGS

####packages/apps/AudioFX/
* d6b01bb Merge "Automatic translation import" into cm-13.0

####packages/apps/Bluetooth/
* 70b1c85 Promotion of bt.lnx.2.1-00010.
* fb1acc1 Merge e7d202553e1e6cc4f69d3a438a5f051d8db1273d on remote branch

####packages/apps/CarrierConfig/
* 72d2f3f Merge 71c423c09ecb7bd6db94fe636afee7588ac8047f on remote branch

####packages/apps/CellBroadcastReceiver/
* 58ec7a1 Merge 5d41ba6d2c3730a939aa631347d8e56d5602a6ac on remote branch

####packages/apps/Contacts/
* 884dfe7 Merge 35e2c69b9a10c30c14d4d23687459999e845ac29 on remote branch

####packages/apps/ContactsCommon/
* 57325e3 Merge 7e6f3258070a5dc7aea0458a204d18818abd7e20 on remote branch

####packages/apps/Dialer/
* 2518452 Merge "IMS: Customize HD icon in CallCard for some carriers" into atel.lnx.2.0-dev
* b716107 Merge edd59c44d8881bf59bbad4aaed2271ddef981dc9 on remote branch
* a693c0b Dialer: Input ,(pause) or ;(wait) when long press * or #
* 9505c36 Merge "Dialer: add upgrade for smart search table." into atel.lnx.2.0-dev
* 4d63918 Dialer: add several simplized Chinese strings for Dialer
* efbf88c IMS: Customize HD icon in CallCard for some carriers
* b9fde19 Dialer: add upgrade for smart search table.

####packages/apps/Email/
* 982b941 Merge 2aaa8e9ed94d799a3887037baabcd2690495489a on remote branch

####packages/apps/Settings/
* 17130bd Merge "Revert "Settings: Fix  Settings App crashing when Tethering data usage stats.""
* 94e8ae4 Merge 50878ce55b762637c5b2092f29c50fb83497797f on remote branch
* 5adc49e Show APNs as per RAT
* f17a7af Revert "Settings: Fix  Settings App crashing when Tethering data usage stats."
* 6144c25 MSIM: Select preferred apn based on subscription id.

####packages/apps/Stk/
* 7490cc5 Make stk app FBE aware.

####packages/apps/UnifiedEmail/
* a7fef54 Merge 4c3f1ffab0865fe62f7b40f713486988717a44b0 on remote branch

####packages/providers/MediaProvider/
* 580c0e8 Merge "MediaProvider: Fix android.process.media crash in monkeytest"

####packages/providers/WeatherProvider/
* 4a176fd Automatic translation import

####packages/services/Telecomm/
* ac9af9e Merge 6253621ec5d4830caf8d99afe0c203f857e35272 on remote branch
* e2ee090 Revert "Phone: Add headset notification when wired headset plugged in"

####packages/services/Telephony/
* 9316ec3 Merge dde7a5fca76655baa51ef5fe16f1fe87f2ff6a51 on remote branch

####system/bt/
* cfac1cd Promotion of bt.lnx.2.1-00010.
* e3f208b Split A2p: Fix for stream failure in remote initiated connection
* 5490772 Merge "A2DP: Check pending a2dp ctrl cmd" into bt.lnx.2.1-dev
* e554595 Merge 7c8f2b2c8c57e0a6d109cfd8e525e7bdab1e26b1 on remote branch
* 8c1fe22 Merge "Bluetooth: Add bdt tool to support test in FFBM mode" into bt.lnx.2.1-dev
* a8d0fdc Merge "Bluetooth : Accept incoming connection as slave" into bt.lnx.2.1-dev
* 2a90c26 Merge "Fixed the racing problem between HAL_CBACK and cleanup function" into bt.lnx.2.1-dev
* d115ee4 BT: Updating bt_config on local adapter property change
* 328b628 A2DP: Check pending a2dp ctrl cmd

####system/core/
* 8215772 init: Add support for slow devices
* 968827e Merge e6784dcee14eaa54bafb49a6e495b670827076b8 on remote branch

####system/netd/
* a77c7c8 Merge 0ab102667ab4ea794a462a278f0a5c58b592e87e on remote branch

####vendor/cmsdk/
* fceb077 Don't unboundedly enqueue transition messages.
* a110c75 Don't unboundedly enqueue transition messages.

####vendor/codeaurora/telephony/
* d452d7c IMS-VT: Add API to get CSretry config value
* 6323841 Merge 8365a5e319abd90adb815ada73ee0b08bf0ed436 on remote branch

####vendor/qcom/opensource/bluetooth/
* 8a3f021 Merge d6f3c8a94b922826112ffb107d028d522f7aae5a on remote branch

####CRDroid Android Nougat source changes of 09-12-2016 End.

09-11-2016
====================

####Device specific Changes of 09-11-2016 Start:

####Device/Quark/
* 991e79a Quark: overlay ena Hotspot 2.0/Passpoint Remove overlays that are default
* 68f8fb3 Quark: init update fingerprint and VZW Volte related
* f2524fe Quark: Add a Init to clean Verizon related to non Verizon devices

####Device specific Changes of 09-11-2016 End.

***

####CRDroid Android Nougat source changes of 09-11-2016:

####bionic/
* 8ed3d3e Revert "linker: Avoid logcat spam in QCOM A-Family"

####build/
* adfe64a qcom: Fix media pathmap for AOSP variant
* 94d4c09 build: repopick: Support squashed commits for Change-Id detection
* 6b4e924 build: repopick: Support projects with less than 10 commits
* 984d329 libart:  Allow adjustment of the base address

####frameworks/base/
* a3da7f0 Merge "Fix: Layout children again when padding changed in AbsListView."
* e2a0099 Merge "Frameworks: Add CHN-CT to String Mapping Table"
* 2dcb318 Merge "Fix 4g plus icon issue in quick settings"
* 27e3e59 Fix 4g plus icon issue in quick settings

####frameworks/native/
* 27034b0 surfaceflinger: hwc1: Fix hwrotation

####frameworks/opt/telephony/
* 622729a RIL: Squash patches for bringing back registerForOn
* 931a257 PhoneFactory: Don't force a preferred mode if the default includes TD-SCDMA
* 232c11a Fix to create network agent.
* 69a80ea Fix ADN query record issues
* c0a21f7 Proper supplementary service notification handling (2/5).
* 60af1eb Skip unknown tags instead of aborting when parsing UICC TLV data
* 900e8ff Implement UICC TLV Data decoding.

####hardware/qcom/display/
* e1364ca msm8960: IQService: Allow more processes to access IPC

####hardware/qcom/media/
* 7384486 Revert "media: Add msm8994, apq8084, and msm8226 symlinks to msm8974"
* 35bf756 Fix up pathmaps

####hardware/ti/omap4/
* 56f4b40 libion_ti: fix clang errors/warnings

####packages/apps/AudioFX/
* c24a31d Automatic translation import

####packages/apps/Dialer/
* 7de0b4c Dialer: Can't show Card 2 call log one card existed
* 0fbf7de Merge "IMS-VT: Fix orientation change not working after back key press" into atel.lnx.2.0-dev

####packages/apps/Settings/
* 7fdce12 Merge "Settings: Pattern display incompletely under split screen"
* 2d69ca2 Revert "Settings: Fix charging mode adb still enable issue"

####packages/providers/WeatherProvider/
* 766f7d5 Automatic translation import

####packages/services/Telecomm/
* 0e7a3c5 Merge "A blank template is not allowed to be saved" into atel.lnx.2.0-dev

####packages/services/Telephony/
* 817b54e Telephony: Fix translatability of network modes
* e95d088 Break MSIM dependency on qti-telephony-framework

####system/core/
* 59ec200 adb: Add wait-for-online command
* f8df5bb utils: Threads: Handle empty thread names

####vendor/cm/
* 8209a9b overlay: Keyguard: Default amPm visibility to false

####vendor/cmsdk/
* 3da45e1 cmsdk: Untangle internal vs. external dependencies

####vendor/codeaurora/telephony/
* 5f3bc91 IMS-VT: Add support to read video call related config flags
* cda37a4 Add a new error code constant for invalid video call number

####CRDroid Android Nougat source changes of 09-11-2016 End.

09-10-2016
====================

####CRDroid Android Nougat source changes of 09-10-2016:

####bootable/recovery/
* 95be77d bootloader: fix seeking the now unique_fd for bootloader message offset

####device/qcom/sepolicy/
* f6882ff Merge "Add search rights to persist file for time_daemon"

####frameworks/base/
* 7638772 Merge "Update the default usb config"

####frameworks/native/
* 2a6b780 input: Adjust priority

####frameworks/opt/telephony/
* 253381f Promotion of atel.lnx.2.0-00010.

####hardware/libhardware/
* 1efcd37 Dim Layer color parameter should only be used for qcom.

####hardware/qcom/gps/
* d43610a msm8960: updates for N

####packages/apps/AudioFX/
* c54ad72 Automatic translation import

####packages/apps/Dialer/
* 9f0a36a Promotion of atel.lnx.2.0-00010.

####packages/apps/Settings/
* 04c96db Restore initPulse() from CM-13.0
* cf4a5f4 Settings: Fix hiding auto-brightness & lift to wake preferences
* 4bb52e6 DisplaySettings: Remove device dependent prefs properly

####packages/services/Telecomm/
* ec1476a Promotion of atel.lnx.2.0-00010.

####packages/services/Telephony/
* 3b3a02c Promotion of atel.lnx.2.0-00010.

####system/core/
* 7c7114c rootdir: writepid to the correct schedTune cgroup mount point
* 51d7ac0 cutils: iosched_policy: Access BFQIO cgroup in /dev/bfqio
* e549bd8 ueventd: Fix bootdevice by-name/by-num link creation

####vendor/cm/
* 726a4fc cm: etc: Mount BFQIO cgroup as /dev/bfqio

####vendor/codeaurora/telephony/
* 6bcdc95 Promotion of atel.lnx.2.0-00010.

####CRDroid Android Nougat source changes of 09-10-2016 End.

09-09-2016
====================

####CRDroid Android Nougat source changes of 09-09-2016:

####build/
* 3db784f NDE63I

####device/qcom/sepolicy/
* 33976ed sepolicy: allow qseecomd to access qsee_ipc_irq_spss device node
* 60c91f9 Add search rights to persist file for time_daemon
* 17cde06 Merge "sepolicy: Allow mmi access boot mode prop"

####frameworks/av/
* e801e12 DO NOT MERGE - stagefright: fix integer overflow error
* 25df135 Impose a size bound for dynamically allocated tables in stbl.
* 0528ae5 fix build
* c923eb3 SoftVPX: fix nFilledLen overflow
* 0fe1837 Fix build
* cdc643d Fix build
* d84db30 SoftMP3: memset safely
* c441929 stagefright: fix possible stack overflow in AVCC reassemble
* 4c749df omx: prevent input port enable/disable for software codecs
* fd8cb9b Fix corruption via buffer overflow in mediaserver
* 6332552 audioflinger: don't call flush/resume if track is removed

####frameworks/base/
* ade584c Fixed a bug with incorrect handling of onUnlockUser
* 6f09a14 Merge "Check uid for notification policy access."
* b08554d Promotion of android-framework.lnx.2.0-00007.
* 794e30d Frameworks: Add CHN-CT to String Mapping Table

####frameworks/native/
* 5caf125 Promotion of android-framework.lnx.2.0-00007.

####frameworks/opt/net/wifi/
* d935fa2 Wifi: Redirect localLog information into logcat

####frameworks/opt/telephony/
* f083620 Dispose pendingMO connection on phone type switch.
* 150b0a4 Add ContentObserver when sms sent limit changed
* c0f6c52 Merge "Fix rild socket disconnect issue." into atel.lnx.2.0-dev

####packages/apps/Bluetooth/
* 0ccf0c0 AVRCP: Update a2dp playstate after AVRCP connection.

####packages/apps/Contacts/
* c6e1825 Promotion of android_ui.lnx.2.1-00006.
* 8a6d154 Fix ClassCastException for ContactsFragment

####packages/apps/ContactsCommon/
* 7f1a9a0 Promotion of android_ui.lnx.2.1-00006.

####packages/apps/DeskClock/
* 49c3733 Promotion of android_ui.lnx.2.1-00006.

####packages/apps/Dialer/
* 24bab4e IMS-VT: Fix orientation change not working after back key press
* 830054b IMS-VT: Make sure modify call progress spinner is displayed always.
* 6bdfac4 Merge "IMS-VT: Handle buttons display in InCall Screen" into atel.lnx.2.0-dev
* f9d8e3a Add back in-call vibration features
* 0b1d8b4 Proper supplementary service notification handling (5/5).

####packages/apps/Email/
* 99e71a8 Promotion of android_ui.lnx.2.1-00006.

####packages/apps/Settings/
* 7ae1673 Revert "Settings: Display network name on statusbar"
* 4fa5fbc Promotion of android_ui.lnx.2.1-00006.

####packages/apps/UnifiedEmail/
* c51b441 UnifiedEmail:db close make email Force close when run monkeytest

####packages/providers/MediaProvider/
* cbcc449 Promotion of android_ui.lnx.2.1-00006.

####packages/services/Telecomm/
* ecdaec8 Proper supplementary service notification handling (3/5)
* b86ed0f A blank template is not allowed to be saved

####packages/services/Telephony/
* 136d33d Cleanup Connections in conference controllers on CDMA<-->GSM change.
* 7e34364 Proper supplementary service notification handling (4/5).
* bf58d4f Revert "XDivert changes for MSIM"
* c9ca2d0 Revert "TeleService: Add support to show call duration when diconnect"
* 7a5859e Revert "TeleService: Add new feature to vibrate when MO call accepted"
* 4876a00 TeleService:implement video conference only support up to 4 participants
* fe437f4 Merge "Make TTY broadcasts protected" into atel.lnx.2.0-dev

####system/bt/
* 40ab0f6 Bluetooth: Add bdt tool to support test in FFBM mode
* 4999e53 Merge "GAP: Handle JV sys busy/idle properly in OPP TX/RX" into bt.lnx.2.1-dev

####system/netd/
* a74f842 Promotion of android-framework.lnx.2.0-00007.

####CRDroid Android Nougat source changes of 09-09-2016 End.

09-08-2016
====================

####Device specific Changes of 09-08-2016 Start:

####Vendor/Quark/
* 57897a8 Quark: Update blobs from Shamu MOB31E
* d921585 shamu: update blobs to MOB31E

####Device specific Changes of 09-08-2016 End.

***

####CRDroid Android Nougat source changes of 09-08-2016:

####android/
* 1c9b997 Add frameworks/support

####bionic/
* 543d852 Inject shim libs as if they were DT_NEEDED.

####build/
* b1dd3ea NDE63H
* 4d3b1df build: remove dotfiles on a make clean as well
* 9354f3d build: Don't create /system/vendor symlink in recovery ramdisk
* 6f9c2e1 build: don't dex preopt by default on linux
* e75b56b02 NDE63G

####device/qcom/sepolicy/
* 4471392 sepolicy: Add DRM device node to sepolicy file_contexts list
* 9994162 sepolicy: allow spdaemon to access cryptoapp device node
* 11f9084 sepolicy: Allow mmi access boot mode prop
* f6e1db1 Merge "Add policy for persist time folder"

####frameworks/av/
* 4035828 Revert "Stagefright: Allow setting high-framerates in CameraSource"
* 5f74d55 Fix 64-bit comparison
* c32383c Merge "audiopolicy: Avoid spurious routing in APM::stopSource" into av-aosp.lnx.2.0-dev
* 9c318e6 media: Move video buffer timestamp adjustment from CodecSource to GraphicBufferSource.

####frameworks/base/
* 69432a8 frameworks: Added listener for NETSTATS_GLOBAL_ALERT_BYTES URI
* a770caa Frameworks: fix living wallpaper exception when reboot

####frameworks/opt/hardware/
* a3d8119 Revert "Add utility methods for reading and writing text (mostly sysfs) files."

####frameworks/opt/net/wifi/
* dcfac3d Kill wpa_supplicant before load driver

####frameworks/opt/telephony/
* bb8ae7f Use ERI to update operator name before updateSpnDisplay() if needed.

####hardware/qcom/bt-caf/
* 7602781 Set wc_transport.stack_bdaddr property

####hardware/qcom/display/
* 3dab510 msm8994: Always include kernel headers in cm builds.
* 4d44070 hwc: Validate display ID in hwc interfaces

####packages/apps/CMParts/
* 66ac5d7 cmparts: Add lights settings
* 1b3debd cmparts: Add a few more helpers for dialogs
* 96f9919 cmparts: Move the CMSettings preferences to CMSDK

####packages/apps/Contacts/
* a8debdb Contacts: Update config to control presence.

####packages/apps/Dialer/
* adecbba Dialer:CallLogActivity re-created when rotating device
* 162a9a0 IMS-VT: Handle buttons display in InCall Screen
* 06fe7f0 Merge "IMS-VT: Set notificationType for IncomingCall when InCallUi is not showing" into atel.lnx.2.0-dev

####packages/apps/Email/
* 5e0bb59 Email: fix some resource leaks under StrictMode

####packages/apps/Settings/
* c31cf12 Settings: Cleanup Battery and Notification Lights commit
* d41b804 [2/2] Settings: Battery and Notification Lights
* adce6ee Open WiFi network when pull out the USB line.
* 374f81c Settings: Pattern display incompletely under split screen
* 28d5d18 Merge "Pre-setup restrictions"

####packages/apps/SoundRecorder/
* 29c110f SoundRecorder: Only attempt bluetooth recording if an adapter is present

####packages/providers/MediaProvider/
* 1031fd9 MediaProvider: Fix android.process.media crash in monkeytest

####packages/services/Telephony/
* 47a0091 Merge "Fix the width of number editable box shows too narrow" into atel.lnx.2.0-dev

####system/bt/
* 5ad7397 Fixed the racing problem between HAL_CBACK and cleanup function
* 05cc9f0 A2DP: Disable BT_HOST_IPC_ENABLED and fix build

####system/core/
* 39bb7f4 fastboot: format f2fs partition instead of just erase
* 96b5793 unpackbootimg: stash EFIDroid changes

####vendor/cm/
* c4e4e0d cm: Create cgroup mount point for BFQ
* 087ec83 cm: etc: Remove unused superuser.rc import
* 58c7d40 cm: charger: Add support for Watch/LDPI devices

####vendor/cmsdk/
* 7be730b cmsdk: Add CMSettings preference helpers

####CRDroid Android Nougat source changes of 09-08-2016 End.

09-07-2016
====================

####CRDroid Android Nougat source changes of 09-07-2016:

####android/
* 1a7071b cm: Switch to the staging/cm-14.0 CMSDK prebuilts branch

####build/
* 661444a NBD90X
* 6d7ed19 build: Fix a few mis-merges
* 1cabda0 build_image: Unbreak verity/FEC generation
* d2f00d1 Allow finer control over how product variables are inherited.

####device/qcom/sepolicy/
* 3590641 Promotion of sepolicy.lnx.2.0-00033.

####external/wpa_supplicant_8/
* b4db19b Fix mistakes in definition of QCA vendor commands for indoor location
* 9255584 Add QCA vendor commands/attributes for indoor location
* 8e491f2 QCA vendor subcommand for LL_STATS extension
* aaa99f5 QCA vendor command to get hardware capabilities
* 06c8550 QCA vendor command to configure GPIO pins

####frameworks/av/
* ec80936 Merge changes I84a8914b,I434c5252,Ic81f305a into av-aosp.lnx.2.0-dev

####frameworks/base/
* 38ce724 Check uid for notification policy access.
* 0181a6a Disallow shell to mutate always-on vpn when DISALLOW_CONFIG_VPN user restriction is set
* 8e7465e Don't allow enable/disable of tuner on lockscreen
* ca08991 Do not display No SIM when sim info not available
* 9bf6f25 SettingsLib: the time is wrong in battery info view.
* d31ef47 IMS: Arrange data, VoLTE icons in correct order.

####frameworks/native/
* 5b11e14 Region: Detect malicious overflow in unflatten

####frameworks/opt/net/wifi/
* 6f6b88c Wifi: Add null check when logging ClientInfo

####frameworks/opt/telephony/
* ee2aaed DO NOT MERGE add private function convertSafeLable
* d940270 Do not allow premium SMS during SuW
* 802c9af Fix rild socket disconnect issue.

####hardware/libhardware/
* 7a0e67f libhardware: Only support tertiary display in QTI_BSP is defined

####hardware/qcom/wlan-caf/
* 2504029 Wifi-HAL: Fix compile error for customer build

####hardware/ril/
* e46f2f2 reference-ril: Downgrade IPV6 pdps to IPV4

####packages/apps/AudioFX/
* 5d47be9 Automatic translation import

####packages/apps/Bluetooth/
* e7d2025 Promotion of bt.lnx.2.1-00007.

####packages/apps/CMParts/
* eeeadb5 cmparts: Set some permissions
* 27cfe78 cmparts: Use the preferences support library
* 02f90a6 cmparts: Use new base fragment for PG settings

####packages/apps/Calendar/
* a096772 Calendar: Fix non-functional "ADD ACCOUNT" button
* 7611ac0 Calendar: Respond to calendar events share intent
* f89b339 Calendar: Add external storage read permission
* 94223ed Calendar: Do not show "Map" action if app cannot be resolved
* f08af7f Calendar: Set the appropriate time for t1
* 7c29d0c Calendar: Persist cursor focus after locking and unlocking
* aff7ee4 Calendar: Ensure prev btn taps directs to prev input field
* e6722f6 Calendar: Persist selected item state after rotation
* 8e72915 Calendar: Fix unit test failure
* 4d3135b Fix alerts in doze mode
* afb77b3 prepareForSave: Dont set time in allday events
* 79c84ff Calendar: Use FIle.createTempFIle when sharing calendar events
* 3af14f2 Calendar: Fix recurrence picker switch style
* aeb71e6 Check date string size before trimming it
* 1397d05 Fix days that are expected to be 3chars ending up being longer
* 2528cf6 Calendar: Support ACTION_VIEW instead of ACTION_SEND
* 03955bb Calendar: Do not auto-save events when importing
* 1bdaa67 Add new Material icon
* 0bc38fe Calendar: Add provisions to show/hide Floating Action Button
* 57b96fb Fix a string for Crowdin
* 453a1eb Calendar: Add Lollipop UX
* 99e4b3b Calendar: Add ability to import/export from sdcard
* a91c50a Support sharing calendar events as .vcs files to MMS
* 2d42104 Calendar: Add a year view
* a4c6896 Calendar: Allow sharing of calendar events through an ics file
* 8f4c301 Add an option for the default view to show on startup
* 3f72fac Allow configuring the delay for snoozing calendar reminders
* ddc7b3d Calendar: Fix Calendar build on M GTS
* 8117611 Calendar: Display a toast when no maps app is installed
* dc190d3 Calendar: Add a 'delete events' function

####packages/apps/Contacts/
* f7ba991 Merge "Fix save contact to wrong sim card"

####packages/apps/DeskClock/
* 3d114b3 DeskClock: Fix Clock style Analog doesn't work in Daydream settings.

####packages/apps/Dialer/
* 46ec870 Merge "Revert "Make FloatingActionButtonController view visible."" into atel.lnx.2.0-dev

####packages/apps/Email/
* 41d601b Email: add write external storage permission

####packages/apps/Settings/
* 8fa6e18 Pre-setup restrictions
* 8fc9246 Add switch button in Settings for Wi-Fi Call.
* b3b21d4 Merge "Settings: Fix settings force close in monkey test."

####packages/apps/SetupWizard/
* 58443a8 SetupWizard: Don't show wifi setup on wifi-less devices

####packages/providers/ContactsProvider/
* b19af09 support preload contact list

####packages/providers/WeatherProvider/
* 823d00c Automatic translation import

####packages/services/Telecomm/
* 0a3bed8 Handling call with handle null or number empty in DirectToVoicemailCallFilter

####packages/services/Telephony/
* 47a77fb Make TTY broadcasts protected
* da788bc TeleService: Switch telephony-ext to a static library

####packages/services/WeatherService/
* 9aebfe4 Automatic translation import

####system/bt/
* d8ae175 Merge "API changes in aptX schduler library" into bt.lnx.2.1-dev
* 8ffc577 Merge "aptX supported needs to be checked during initialization" into bt.lnx.2.1-dev
* 2805ac7 Bluetooth : Accept incoming connection as slave
* 7c8f2b2 Promotion of bt.lnx.2.1-00007.

####system/core/
* cf94d3a debuggerd: verify that traced threads belong to the right process.
* 556d4ad init: Fix for handling -p argument in the write command
* 5f94247 init: Don't launch class main in ffbm

####system/extras/su/
* 613a37d su: daemon: Stop leaking child argv
* bb933f9 su: utils: Stop leaking a string
* faf9e29 su: appops: Free memory with delete
* ee2a82a su: Use the AppOpsManager operation enum instead of hardcoding

####vendor/cmsdk/
* f15f366 Automatic translation import

####vendor/codeaurora/telephony/
* 1cfcb56 IMS: Add interface API to configure handover status

####CRDroid Android Nougat source changes of 09-07-2016 End.

09-06-2016
====================

####CRDroid Android Nougat source changes of 09-06-2016:

####android/
* 6b05bbb Fetch our fork of broadcom libbt

####external/ebtables/
* d675c8a ebtables: Android makefiles to build ebtables on Android

####external/ffmpeg/
* b50a323 ffmpeg: Update build flags

####external/koush/ion/
* 9e43bcd 219
* 92a3e51 test for 714

####external/toybox/
* 00a7af6 toybox: Add link for ls
* 337c072 Teach sed s/// how to handle [:space:] type sequences.

####frameworks/av/
* 0fc234e audiopolicy: Use audio_session_t consistently for AudioSessionInfo
* f6e4ae6 libstagefright: Make it possible to skip OMX buffer reallocation
* 067bedf audiopolicy: Constrain session events to music streams
* 7ecb3c6 mediascanner: handle DATE tag
* ef50ba3 stagefright: Fix HEVC in MKV for most clips
* 821c298 audiopolicy: Add AudioSessionInfo API
* 2d856c1 stagefright: Improve FLAC and WAV support for 24-bit
* c597bf4 stagefright: Support MP3 in MPEG4 containers
* 35cbc3d audio: add support to return unreleased frames

####frameworks/base/
* bd8d9d8 Update the default usb config
* a3238fe Merge "Interface to check for deferred messages"
* fe5803a Fix: Layout children again when padding changed in AbsListView.
* 80c07c8 Don't start wallpaperManagerService when in power off alarm mode
* 8860a8a Don't remove preferred activities when in power off alarm mode

####frameworks/native/
* 58b0fc4 appops: update index
* 5be97f1 surfaceflinger: fix missing include

####frameworks/opt/telephony/
* 66ccd86 Promotion of atel.lnx.2.0-00009.

####hardware/libhardware/
* 69dc7fe Memory leak fix during sensor HAL initialization

####hardware/qcom/audio-caf/msm8974/
* 3b37444 policy_hal: Update policy hal for N

####packages/apps/Bluetooth/
* 7c8f90a Merge "BT: Send broadcast for audio state change" into bt.lnx.2.1-dev
* d9afb38 Merge "HFP AG: Broadcast disconnected state while BT is turning off" into bt.lnx.2.1-dev
* 524e678 Merge "AVRCP: Fix for wrong metadata update and play position" into bt.lnx.2.1-dev
* 5ccfc1b Merge "Bluetooth: Adapterservice Cleanup and unbind conditionally" into bt.lnx.2.1-dev

####packages/apps/CMFileManager/
* 578f0a0 cmfm: Use FileProvider for serving files
* 0c04e1d Fix mountpoint parsing

####packages/apps/CMParts/
* 767b7c6 cmparts: Add a base fragment for easier transition

####packages/apps/Calendar/
* 777664a Calendar: Optimize the UI of Chinese calendar text
* 46e0604 Calendar: Optimize the UI of calendar widget
* 282003c Calendar: Support display lunar/festival when Language is Chinese

####packages/apps/CarrierConfig/
* 18e72fb Import national-roaming settings from f/b
* e0fabb1 Telefonica MMS Max sending limit files Added
* a6c5b33 Enable enabledNotifyWapMMSC for Telefonica Europe carriers
* 8e25589 Set voicemail's notification persistent for O2 UK
* 5690b2e Add carrier config for Smartfren for IMS support RENDANG-525

####packages/apps/CellBroadcastReceiver/
* 5d41ba6 Promotion of atel.lnx.2.0-00009.

####packages/apps/Contacts/
* 487fae9 Merge "Contacts: fix the config mechanism for presence" into android_ui.lnx.2.1-dev
* b343d8d Merge "Fix FC when drag delete call log to split screen" into android_ui.lnx.2.1-dev
* 459b8c0 Merge "Fix contact number display uncomplete in split screen" into android_ui.lnx.2.1-dev
* cf2849c Fix save contact to wrong sim card

####packages/apps/ContactsCommon/
* d09b70c Fix save contact to wrong sim card

####packages/apps/Dialer/
* edd59c4 Promotion of atel.lnx.2.0-00009.
* d9eafd4 Merge "MSIM: Dismiss pending dialog on incoming call notification." into atel.lnx.2.0-dev
* 4720ed5 Revert "Make FloatingActionButtonController view visible."
* ffba6d8 IMS-VT: Set notificationType for IncomingCall when InCallUi is not showing
* edefa46 Merge "IMS: CallLogs:FR33084_VoWiFi_Phonebook" into atel.lnx.2.0-dev

####packages/apps/Settings/
* b5a364b Merge "IMS: Gray out Wifi calling settings during call"
* 9cc47e1 Merge "Settings : fix force close in monkey test"
* 2209d9e Merge "Settings: Occurred "com.android.settings" force close 15 times at java.lang.IllegalArgumentException: cannot apply policy to UID 1001000 at monkey test mode."
* 14906bc Settings: Fix settings force close in monkey test.
* 2802ec2 Merge "Add package overlay support for carrier" into android_ui.lnx.2.1-dev
* 3ecf8bc Merge "Bluetooth: PBAP: Add support for PBAP UI preference" into android_ui.lnx.2.1-dev
* f079fb6 Merge "Telephony: Fix issue of APN restore dialog displayed forever." into android_ui.lnx.2.1-dev
* 9b5f5e3 Settings : fix force close in monkey test
* 4da69d9 Promotion of android_ui.lnx.2.1-00004.
* 588dab6 Settings: Occurred "com.android.settings" force close 15 times at java.lang.IllegalArgumentException: cannot apply policy to UID 1001000 at monkey test mode.
* c5a8073 IMS: Gray out Wifi calling settings during call

####packages/apps/UnifiedEmail/
* b04f958 Promotion of android_ui.lnx.2.1-00004.

####packages/providers/ContactsProvider/
* 63e0484 Promotion of android_ui.lnx.2.1-00004.

####packages/services/Telecomm/
* 6253621 Promotion of atel.lnx.2.0-00009.
* d0d1710 Merge "IMS: CallLogs:FR33084_VoWiFi_Phonebook" into atel.lnx.2.0-dev
* fd9fb2b Merge "handle potential emergency numbers properly." into atel.lnx.2.0-dev

####packages/services/Telephony/
* dde7a5f Promotion of atel.lnx.2.0-00009.
* 60274be Merge "Prompt Mobile data is not available while accessing voice cf" into atel.lnx.2.0-dev
* 2377b04 Merge "Fix pluse code is unable to show for CDMA MO call" into atel.lnx.2.0-dev
* 192a9b5 Prompt Mobile data is not available while accessing voice cf
* 3f0438d Merge "MSIM: Set the SIM as default OutgoingPhoneAccount when single SIM is inserted" into atel.lnx.2.0-dev

####system/bt/
* 0967513 API changes in aptX schduler library
* eec753a aptX supported needs to be checked during initialization
* e7cb9a8 Added Remote Device BD address to Outgoing role switch blacklist
* 9d594b7 Enbale Audio track for user builds
* 707851f Merge "Dequeues direct connection request during cancel conn operation" into bt.lnx.2.1-dev
* 61b79d9 Merge "Bluetooth : GAP : Add boot timer permission for Cert tools" into bt.lnx.2.1-dev
* 151f1f6 GAP: Handle JV sys busy/idle properly in OPP TX/RX
* 42073b0 Bluetooth: Fix DUT cannot ccnnect remote headset BT off/ON
* 8f41b54 Bluetooth : GAP : Add boot timer permission for Cert tools
* cf31c9e Merge "Just clear IB_CFG_DONE on receiving Peer config request when channel open" into bt.lnx.2.1-dev
* 95da17b Merge "Bluetooth: KW fix for gatt test tool memory failure" into bt.lnx.2.1-dev

####system/extras/su/
* 810f96d superuser: Use service-specific init.rc
* 7758857 su: Fix appops id

####system/vold/
* a3fb20c cryptfs: Fix double counting of decryption failure

####vendor/codeaurora/telephony/
* 8365a5e Promotion of atel.lnx.2.0-00009.

####CRDroid Android Nougat source changes of 09-06-2016 End.

09-05-2016
====================

####Device specific Changes of 09-05-2016 Start:

####Device/Quark/
* bffebcc Reenable aut power mode

####Vendor/Quark/
* b67cb00 Add missing Libs. Update VZW dependency app and frameworks.  Add all VZW dependency (app, libs and frameworks) from Nexus 6
* 53832ed shamu: update blobs from MOB30W

####Device specific Changes of 09-05-2016 End.

***

####CRDroid Android Nougat source changes of 09-05-2016:

####external/toybox/
* eed9ed4 Replace loopfiles' failok with WARN_ONLY open flag.
* 7f7907f Export notstdio() wrapper.
* 19394fa Fluff up cmp tests.

####frameworks/base/
* 46bde45 Promotion of android-framework.lnx.2.0-00006.
* a586516 Keyguard: Fix incorrect sim pin code counting issue

####frameworks/native/
* e9abc17 surfaceflinger: Add missing code in opaque check
* 66a7233 surfaceflinger: Enable blur for HWC1

####frameworks/opt/net/wifi/
* 1c94f91 Promotion of wlan-aosp.lnx.2.0-00004.
* 6db3623 Merge "sap: Update countrycode during SAP Turn on" into wlan-aosp.lnx.2.0-dev

####packages/apps/Dialer/
* c2dc86a VideoCall: preview before upgrade video call is accepted.

####packages/apps/Settings/
* 0dec0be Merge "Settings: Selections of Home app are lost" into android_ui.lnx.2.1-dev
* 32455f8 Telephony: Fix issue of APN restore dialog displayed forever.

####packages/apps/UnifiedEmail/
* 60ea83a Merge "UnifiledEmail: Email force close issue when Discarding an email" into android_ui.lnx.2.1-dev

####packages/providers/MediaProvider/
* 746bfec MediaProvider: catch data exception to avoid crash

####system/netd/
* 0ab1026 Promotion of android-framework.lnx.2.0-00006.
* 8b9872d Merge "SoftAP: Notificate the STA (dis)connect message."

####CRDroid Android Nougat source changes of 09-05-2016 End.

09-04-2016
====================

####Device specific Changes of 09-04-2016 Start:

####Kernel/Quark/
* 4968e7d  wake_gesture: Fix DT2W for quark

####Device specific Changes of 09-04-2016 End.

***

####CRDroid Android Nougat source changes of 09-04-2016:

####android/
* b743cc4 cm: Switch to CM Calendar and DateTimePicker forks
* e4c0ae0 cm: Multiple updates

####bionic/
* ca40c4b linker: Avoid logcat spam in QCOM A-Family
* 2facf47 libc: kryo: Override aosp routines
* 79b0c07 linker: Update LD_SHIM_LIBS parser function
* 21c97f2 linker: Update find_library call for shimlibs
* 9ace256 bionic: Sort and cache hosts file data for fast lookup
* 1b00fdd bionic: Teach fnmatch(3) to handle UTF-8 characters in patterns
* 6069ffc linker: Allow text-relocs for x86 (only)
* 5918451 Don't leak sockets if setsockopt() or fchown() fail.
* a4dea94 linker: Add support for dynamic "shim" libs
* a440435 bionic: Let popen fall back to /sbin/sh
* 23ed1c8 bionic: Allow devices to add device specfic static libs
* 8aeb88c bionic: Add flag to restore legacy mmap behavior

####bootable/recovery/
* 7676814 Convert recovery to use BoringSSL instead of mincrypt.
* 56c12f7 recovery: libverifier: Add fs_mgr header
* f03628f sr: Adjust for changes in sideload code
* 758fd99 recovery: Cleanup touch UI code for N
* 5f0f592 recovery: Add new required libraries and silence warnings
* c919095 sr: Remove dialog usage from backup service
* 9cccf8f recovery: Include libc when building libminiunz_static
* ccdc92b recovery: Include libselinux when building libmake_ext4fs_static
* 2452ff6 recovery: Update src files for N
* efb01d5 ninja-build: don't use $(shell) in other Make constructs [4/4]
* 99ace49 recovery: Initialize menu_show_start_ to avoid crash
* 966d093 Mount pstore filesystem while in recovery
* c664a11 recovery: Add wipe system partition option
* 9062cac ui: Also detect KEY_HOME
* 07afc27 recovery: Only set relevant sysbar state flags
* 05b793a recovery: bu: Make 64-bit clean
* 113a554 recovery: Implement sysbar
* d35a865 recovery: handle back button when navigating recovery logs
* 60fb71f recovery: Remove empty header line
* a23082f recovery: don't override selinux for cache partition
* 22ed705 recovery: User recovery shouldn't allow mounting system
* fe9873f sr: Deep rainbow integration
* 6341a46 recovery: mount without selinux for update
* 90784ae recovery: rename remount_for_wipe
* de11e30 recovery: Minimize headers for "Apply update" menus
* 4c7216c recovery: Show menu headers
* 3f9edba minui: accept RGBA and treat it as RGBX
* 9b244ce recovery: Remove insecure wipe from menu on user builds
* e1807be recovery: Fix dependencies
* 02925eb recovery: Offer to format if data wipe fails
* 3d8e35f recovery: Menu rewrites and cleanups
* 61bf52f recovery: Fix media wipe
* bd238be recovery: Fix mount_for_wipe
* 6a7ea87 recovery: Fix recursive rm wipe of data
* 67eacf1 recovery: Enable the menu for User builds
* e4bebe7 recovery: fstools: Honor TARGET_USES_EXFAT
* 6b4bdb2 recovery: Remove "Supported API" message
* 4fb251d recovery: Drop dependency on mkfs.f2fs
* 97f7cf6 minui: don't drop EV_ABS (touch) events
* 5f7b5ed recovery: Fix size of text array
* f5d8c1a recovery: Assimilate minivold
* 82b7215 recovery: fstools: symlink sgdisk so we can actually use it
* 82f653a recovery: Switch to CyanogenMod branding
* 079fb85 fstools: Invite sfdisk to the party
* 4318de4 recovery: Fix mounting f2fs partitions
* 5f2e92a sr: Set context for minivold
* 87a0687 sr: Fix build when oemlock plugin is enabled
* ea2bd37 update-binary: support reboot_now on older recoveries
* e937cbf minui: support to pan display (FBIOPAN_DISPLAY)
* ffd96f2 recovery: Separate blkid.tab for vold in recovery
* 0e55012 recovery: Allow devices to reboot to download mode
* 114d4bf Don't disable including TARGET_RECOVERY_UI_LIB if exists
* 25a8c84 recovery: autodetect filesystem type
* 91f0130 sr: updater: Fix multi-stage docs
* f13b5e7 sr: Fix menu wrapping
* dc17bd7 Allow custom bootloader msg offset in block misc
* 3b07321 Do not wipe block misc on bootloader msg update
* 32834ad install: Ditch the generic error
* 2ec43ad recovery: Always include ext4 stuff
* 86ee130 sr: Allow device-specific recovery modules
* 2f7a641 sr: Dejank the menus, fix colors
* d7d94ea sr: Fix the progress bar
* 1d299d4 sr: Touch UI
* 1013389 sr: Return to main menu after selection
* 0db47e6 recovery: Handle oemunlock command
* b5940d0 recovery: datamedia support
* eec4b60 recovery: Provide caching for sideload files
* daa6cbe recovery: bu: Implement backup/restore
* 869a076 recovery: Provide sideload cancellation
* 910a87c Blank screen during shutdown and reboot
* 803eaa9 recovery: turn on the backlight in recovery mode
* fd7add9 recovery: Awakening of MiniVold
* 9c706d4 sr: Include vendor init trigger
* ea39da0 Add back and home key handling.
* 656e619 sr: Clean up f2fs tools (part of fstools now)
* f3914c8 sr: Add fstools, update build configuration
* 56dbfa5 OMGRainbows
* c1320bc sr: Enable zip/unzip commands
* 1a4af28 sr: Puke out an /etc/fstab so stuff like Busybox is happy
* d539b30 sr: Get a proper shell environment in recovery
* 78e77f2 sr: Use pathmap for recovery
* 2b5c4b9 mtdutils: Fix mounting partitions by-name
* ce1f1ef bootloader: Silence /misc partition error
* 6bd3784 Remove ext4 guards
* 17313d6 Allow f2fs to reserve bytes for footer when formatting
* a8c7a5b recovery:updater: Changes to support 32->64 bit upgrades
* 5304c95 recovery: Allow device-specific reboot reason

####build/
* 5f4e92b NDE63E
* 793087a Revert "Remove mkyaffs2image references."
* 801e826 Add WITHOUT_CHECK_API guard around checkapi
* 2c65ad0 kernel: Add MAKE_FLAGS to kernel header generation
* b9efdda releasetools: Fix py3 issue in QC change
* c854767 build: add BOARD_GLOBAL_C[PP]FLAGS to TARGET_GLOBAL_C[PP]FLAGS
* c58f324 main: Use date -d on OSX
* 8eca93c core: Fix build_{date,number}
* d708cde repopick: handle revisions with slashes
* e00005e build: Re-add I_WANT_A_QUAIL_STAR
* 995b7dd Revert "build: don't overwrite flags from BoardConfig"
* 7956b22 build: don't overwrite flags from BoardConfig
* e351856 repopick: don't re-pick duplicate changes
* 5b8fb18 envsetup: fix lunch
* d340b34 build: Don't add cm jars if cm sdk is disabled
* da5152c releasetools: don't attempt to read fingerprint on unified devices
* 9b24405 build: Kill colors
* 24914d9 All operating systems are beautiful
* 5cabf4e qcom: Properly select media hal root
* adcff5d repopick: try to use remote's default revision
* 8e3f781 kernel: Fix libelf location on nougat
* cd2774d releasetools: Fix LoadRecoveryFSTab args order
* 3ed444b2 ninja: build: dt: Move to in-build directory search
* 04d05a3 releasetools: Fix mismerge
* 1b54629 build: Fix py2 support
* dcbf987 build: Add build flag to disable CMSDK usage
* 7433ac0 core_minimal: Change make_f2fs to mkfs.f2fs
* 930ffcd Add workaround for iTerm2 integration on macOS
* 6db9165 core: Fix boot/recoveryimage colors
* 28f5fe0 build: Remove --detect_android_echo to properly issue echo commands
* e891722 core_minimal.mk: Remove duplicate packages
* 19445d4 build: Source a CM-specific global BoardConfig
* 8761f3b build: Use the password manager for the verity key if possible
* 74b40e6 build: Let the verity signer and metadata builders ask for a password
* 00b3702 Conditionally skip dex-preopting specific prebuilts.
* aa18921 build: add kernel header dependency if module uses kernel headers
* ab3c14e build: Fix caf and aospremote
* 5809c0f ereleasetools: Allow for custom boot image signing tools
* 6957311 Avoid accidentally using the host's native 'as' command.
* ab48d3a envsetup: Fix aosp & caf remote
* ad0cd9a build: Fix manual invocation of aar targets.
* 00cbf05 build: Make sure to check for variable definition during execution.
* e6907e7 build: allow to set a consumer proguard file
* efe58b2 build: skip 'ro.product.device' using  new macro "TARGET_SKIP_PRODUCT_DEVICE"
* d8287a3 build: Add BOOTIMAGE_EXTRA_DEPS for BOOT_SIGNER products too
* 8da78eb build: Add MTK support
* 2deb507 build: add cmts config to global build
* 6e57a7a Preventing default locale from being overridden because of buildinfo.sh
* 495effd envsetup: fix mm under zsh
* 375f0eb build: better compatibility between zsh shells
* fb27ae0 envesetup: mmm/mmma: fix for zsh
* 390b7a5 releasetool: add OSIP partitions specifics
* 434f7cd envsetup: cmgerrit: fix for zsh
* daf7b54 envsetup: add function to detect shell
* aeced17 build: e2fsck missing from emulator
* ad8feb2 ota_from_target_files: Don't validate data signatures with data wipe
* b0e8b89 Implement 'mmap' command
* 58ee403 build: Enforce checkapi-cm on system image gen.
* 71fbe14 releasetools: Don't extract BOOTABLE_IMAGES when signing target files
* e63a4c0 prebuild: compress shared libraries in prebundled apks
* 0c9342f releasetools: Replace key values in permission files during re-signing
* 42d37a4 build: Always run checkapi when building system image
* c141283 envsetup: dopush: fix error when device is not connected
* 4a7e59a releasetools: Use the first entry of a mount point when reading fstab
* e295282 Revert "binary: Generate dummy rule for relocated protobuf headers"
* 3522a3a binary: Generate dummy rule for relocated protobuf headers
* f297520 binary: Don't run protobuf header relocations if origin/target are the same
* f8530d6 binary: Allow specifying a path for generated proto headers
* 5fef4c4 mms: introduce a shortcut to quickly rebuild kernel/boot.img
* 0a9db19 py3: update all the things
* 1674050 py3: post_process_props
* 424e41b py3: java-event-log-tags
* 4e34e62 py3: java-layers
* d97db05 py3: product_debug
* 4d7046e py3: merge-event-log-tags
* f1f0d83 py3: compare_filelist
* 8a083e6 py3: update check_boot_jars
* 1f8934a py3: update checktree
* 354e9bf py3: parsedeps
* 5345349 py3: filter-product-graph
* f8cb027 py3: fileslist
* a722c8a dopush: Add support for OS X
* 4cec52d img_from_target_files: Imports added to fix the script
* 209a2c2 build: recovery: Support extra recovery resources
* b8eab19 Permit redirection of vendor to system
* a0676a9 envsetup: Remove Busybox references
* 408f894 eat: GTFO after done eating
* f70646d build: Add option to disable block-based ota
* 2893bc6 build: Disable relocation packing on recovery and utility executables
* 3c4fe9b Conditionally create symlink /system/vendor if needed
* 739af47 build: create dt.img task
* f195fc2 build: fix dopush with zsh
* 4773547 build: skip checking boot jars by default
* 3126def build: Introduce ainfo, aerror functions
* 1e8e3c2 mka: allow mka to be run from anywhere in the tree
* c9ef137 build: Remove extra $ to properly parse build number file
* 593f696 Fix OSX support for new CLI Tools (starting with 7.1)
* cf4e320 build: Make sure we're building our secondary resource package as dependency.
* 471cfc5 build/core: Allow EXTERNAL_CLEAN_TARGETS to dump vars.
* 3b03ae3 build/core: Inherit vendor/* makefiles for check-api.
* 73521af build: Ignore filters on platform library.
* af57c2a build: Add IGNORE_SUBDIR to clear vars.
* 95cac5a build/core: Create means of ignoring subdir layer for packages.
* 09d4bf3 build/target: Include CM platform jar in system server.
* f1700bd [2/3] CmHardwareService: add cm hardware jar to system server
* ec0000c Themes: Include tm command line tool
* 9f7d548 img_from_target_files: Skip oem.img in fastboot image creation
* 673d8ac build: Fix import build step.
* ae39ee9 build: Separate commands in recovery foreach loops
* d0da6a7 build: Create a oem image when BOARD_OEMIMAGE_FILE_SYSTEM_TYPE is defined
* 7a62bc9 build: allow using host flex binary
* adbda11 product: Let a device customize its own locales
* 4056f13 Apply correct, optimized mfpu compiler flag for ARMv7-A Cortex CPUs
* 21e2f0c Force bsdiff for recovery_from_boot.p if not using GZIP
* d99981e build: Enable custom ccache cache dir for Android
* 8e4949d build: Fix extra userdata generation some more
* 041e864 build: Fix extra userdata generation
* bb3f5a8 build: Allow packaging of factory image files into target files
* 193c001 misc_info: Add factory script location to misc_info when available
* 4626bb0 Allow setting the recovery density separately from the aapt config
* 12c0c30 build: Fix device detection for a few of the envsetup commands
* 704b0b3 build: Fix image creation for F2FS-only configuration
* 31303c5 minnow_max: search for cm.mk in additional directories
* 189aeb3 envsetup: repolastsync
* 7cbb9fa otasigcheck: Extract the key
* cfdc6dc build: Add the factorypackage target
* 04fb0c9 Remove LatinIME as it is included per target in vendor/cm
* 77d2d06 Allow dopush to load binaries onto the "wrong" device
* 6c1cb45 envsetup: cleanup the full list
* 6bddfc3 lunch: sort the choices
* 03edafc build: avoid recovery patch if device setup can't do it correctly
* 0fa5d0c envsetup: add mk_timer
* 833ced8 build: Move msm899x FLAC metadata flag to qcom_utils.mk
* 3d975a2 Generate extra userdata partition if needed
* 828e886 Colorize more target file output
* 5696c35 build/core: Define find-other-aidl-files.
* 12d0894 ota: Include full boot images when imgdiff fails
* 3b1cb2e ota_from_target_files: Fix path for SkipNextActionIfTargetExists
* 8c4570a releasetools: add compatibility for full ota functions with incrementals
* 1124fcb Add support for mediatek platforms
* f174f8d build: Update install tools packaging for target-files support
* b658470 releasetools: Add bootable image signing
* 5918523 releasetools: Store and use the dt image file through target files
* 3791e4d build: Add changes to release tools and mkbootimg
* ea9fe34 Fix the extra dt.img compilation issue.
* 6f2a676 Fix case where boot/recovery.img were being built with wrong params.
* cb09a98 Build: add DT image variable to Makefile
* 7e181e3 build: Add support for device tree in boot.img
* 1c141f9 Enable ADB by default when ro.adb.secure is not 1
* 52bd30d Don't enable ADB by default on userdebug builds
* 3cbdc60 dopush only tries to push if its arg doesn't fail
* f165ed4 add unpackbootimg to otatools
* ec0e138 Revert "Add handheld_core_hardware.xml to telephony base"
* 24eb996 build: Add support for Kurdish
* 8558aff build: Remove OpenWnn IME from target config
* f120d1b build: Add support for Luxembourgish
* 6207238 build: Add support for Asturian
* 23f3adc releasetools: Add radio images to fastboot packages
* e979336 build: releasetools: ota: Add support for 32-64 bit upgrades
* be4dde4 build: Only set capabilities if provided
* 17420b5 build: ota: Support for install tools in /tmp/install
* d21de54 releasetools: Store the build.prop file in the OTA zip
* 8b5390c build: Add an option to block non-enforcing builds
* c09e79a core: Get the RIL variant path into the global includes
* 93e0eef Add ddclient function for debugging with DDD
* 958b860 releasetools: clean up residual targetfiles-* dirs in /tmp/
* 36289d0 envsetup: new function cmka
* ad34ffe build: fix dopush for SystemUI
* ba1e913 releasetools: allow devices to specify a custom make_recovery_patch
* 2eb4fa6 Improve cmremote
* 6585d6e build: Parse TARGET_COPY_FILES_OVERRIDES late in the setup
* 3bb8b52 Fix ro.build.product not found by ota_from_target_files in some cases
* 629d4c2 otasigcheck: Go back to the key-rewrite check.
* b28332f core: Enable -mcpu=cortex-a9 flag for Cortex-A9 cpu variant
* 701be7a buildinfo: only set ro.build.product on non-unified devices
* b3b6bd9 core: Enable -mcpu=cortex-a8 flag for Scorpion cpu variant
* 4dc90a4 Add ext2, ext3, and vfat to releasetools
* acf468a releasetools: ota_from_target_files: add FullOTA_PostValidate
* 903218b build: Ensure /system unmounted at install start
* 6e99b14 ota: Let devices specify their own recovery-from-boot.p installer
* 5912918 build: clean up otasigcheck
* 102a51a build: Use project pathmap for recovery
* 85ed4c0 build: Handle custom boot images properly
* dd87932 ota: Build uboot bootable images when necessary
* 1219e50 Edify: Add/Update abort messages for some asserts
* 0f7fffc Allow devices to specify certain ro. props via TARGET_UNIFIED_DEVICE
* bc570b0 Redo BOARD_CUSTOM_BOOTIMG_MK support
* 26debd8 build: recovery: Support adding device-specific items
* ebf4e18 Fix inheritance of PRODUCT_PROPERTY_OVERRIDES for CM audio files
* f510fa9 build: Don't build video editor libraries
* 4141537 build: Fix some colored build issues
* 3f7085e Colorize javac errors
* aed89fe product_config: Set CM_BUILD priority above TARGET_BUILD_APPS
* 07a5351 Remove HomeSample from builds
* b1c1744 Remove nulls from the edify generator.
* 64b2cf3 Fix file-size stats on OSX
* 94eae61 build: fix bash completion sourcing
* be27157 envsetup: export ANDROID_BUILD_TOP earlier
* 60c0268 Consolidate bash version checks
* 7d60c9b [HAX] Allow per-target dtbTool
* 7cf5126 Build: Add support for specifying build variant in brunch/breakfast
* 4b5da36 ota: Fix recovery-script cleanups in block mode
* d178da1 ota_from_target_files: Validate signatures after possible data wipe
* 75f7b1b Edify: Add AssertSomeBaseband
* b54f233 ota: Include copies of the recovery scripts even if shipping in block mode
* 265e41e qcom_utils: Make "is-vendor-board-platform,XX" depend on BOARD_HAS_XX_HARDWARE
* f965207 envsetup: dopush: set file permissions on files pushed to /data too
* c0f334d envsetup: fixup dopush
* 0a9101a build: Store the jenkins build number in misc_info
* 5dd25c2 ota: Make sure we don't install on top of an incompatible system
* da6a903 Don't set CCACHE_BASEDIR if its already set
* de0f5ef build: Include an extra device.mk
* b4139ef build: Add new public keys to recovery
* fcc2967 build: Set ccache base to build top
* eb36407 build: use /usr/bin/env to call python
* 8ee4701 Store the base64 release key in the OTA zips
* 90e5776 tools: getb64key - print the base64 version of a PEM public key file
* 7474177 build: edify: use set_metadata for backuptool
* 9cbaa5a Store the value from TARGET_OTA_ASSERT_DEVICE to a file
* a1c070d Allow individual projects to enforce a property's value
* 4c4b0c5 build: Add QCOM target-specific config
* af980b0 build: Add support for PRODUCT_COPY_FILES_OVERRIDES
* d0a136e envsetup: Mark zsh as compatible
* 5783c60 envsetup: drop unnecesary exports
* 3bf11d3 envsetup: do not print an error if complete fails
* 7cf6421 core: main: remove all the spam about including make files
* dbc2da1 envsetup: Fix remote functions to deal with symlinks
* 303cff6 build: Add cafremote command to envsetup
* b539cba For user builds, use a release build id in the description if one exists
* f7441fd Don't make assumptions about the formats of build descriptions
* 6e7faf2 cm: Fix global selinux policy inclusion
* 2ddc0ab build: Add script to generate extra images
* 8f2b5ea build: Add support for vendor product and device name
* 0871c95 Store the path to the ota file generator where it can be reused
* ac301d8 build: Don't run backuptool on GMS builds
* b882bd0 Add a unique build number to every build
* b2483ae Add PRODUCT_BOOTANIMATION
* 47f68cb envsetup: Wait for device in installboot/installrecovery
* 1e40e11 build: allow dopush to work properly with network adb
* a0406a9 recovery: Always allow the CM release key
* 597683b envsetup: Fix installrecovery for new fstab format
* a87df3e eat: Support v2 fstabs
* c480315 envsetup: add a helper to fix "out/target/common" not being really common
* b14c44b build: get rid of the sparse expand stuff
* eb23e7c envsetup.sh: add missing dquotes
* 7f9b323 dopush: push files to /data too
* b7dd9cd Sign final packages with a different key if requested
* 6678cc6 lets make the lunch list look a little neater
* 9086a3d add adb to the disttools
* f4d0d6a repopick: initial commit
* 2f6ce10 envsetup: use $(CURDIR) for getting current directory
* f3fcc4f eat: get the proper MODVERSION
* ca93c77 cout: move to $out
* 98f6844 envsetup: Make installboot work in recovery mode too
* 997acff eat: Eat using adb sideload
* 841b9a8 print CM_VERSION in build config
* eefa346 envsetup: include bash completion script from vendor/cm
* f284b49 bacon: generate cm package
* a078cbf envsetup: Don't tread on my $PROMPT_COMMAND
* b8996fe envsetup: push to connected device only if it is $CM_BUILD
* bd6b6fc build: Update domain name
* c8126ad build: Add board platforms to qcom_utils
* 5e9e8a8 mka: change how make is called
* 9016d68 omnom (brunch + eat) command
* be1c376 build: Add "installrecovery" command
* e161bfc cleanbuild: add *.zip.md5sum to installclean_files
* 17abb37 dopush: improvements
* 8f1518e build: work around missing readlink -f on Mac
* 7fa283a envsetup: set OUT_DIR to an absolute path always
* ea0a043 build: Add "installboot" command to install boot images
* 068d3a1 build: Add "aospremote" command
* ba47966 envsetup.sh: Fix the `reposync` function
* 89ddb12 build: Remove wallpapers from full_base.
* 6d75e9c build: Add Qualcomm's helper macros
* 51f9002 envsetup: Add some more commands
* 786acd9 update ota_from_target_files to handle mounting/unmounting for backupscript
* 170ed34 Add recoveryzip target. Import recovery building/porting tools.
* 5e77207 env: implement the repodiff command
* f70cd99 build: Stop installing the sample APN list
* 438f588 makerecipe: WIP to generate manifest branches for releases
* 6a9ea34 Modular backuptool.sh.  Executes backup and restore methods defined in arbitrary /system/addon.d/*.sh scripts.
* 6905f63 Note that update-api is a lie.
* 3a71495 eat: Automated install of fresh builds
* a36079f Disable dataroaming by default
* d19f2bb build-with-colors: moar colors
* 52dc4ce build in colors: Install outputs in blue/yellow [basic ics version]
* e618004 Add ro.cm.device to build.prop
* ea385b6 Allow override of device asserts, including multi-device support.
* 4665e35 Squashed commit of breakfast/brunch commands
* 21387c4 roomservice delivers you lunch combos from the CyanogenMod github.
* 919e300 Add otapackage support for backuptool
* b1a3b6d build: Preliminary support for CM product builds
* f248811 add support for custom releasetools
* 210d6ac add support for overriding build.prop settings.
* 7e1ad6e make bacon
* 4fa6b80 envsetup: cmremote,cmgerrit,cmrebase,mka,reposync
* 0a09be8 ota: Remove cruft we don't care about
* fa6ab02 build: Inline kernel building as a buildtime task
* 6621b20 Allow a device to generically define its own headers

####device/qcom/sepolicy/
* 6ef224c sepolicy: Remove faceproc execmod
* a3ba799 sepolicy: Move qti_debugfs_domain to system/sepolicy

####external/ffmpeg/
* 3512ed3 Changelog: update
* 1d90326 avformat/avidec: Fix infinite loop in avi_read_nikon()
* 1b47c27 avformat/utils: End probing if the expected codec surpasses AVPROBE_SCORE_STREAM_RETRY
* cd91aaa avcodec/aacenc: Tighter input checks
* 2858f77 avformat/wtvdec: Check pointer before use
* fe7366e libavcodec/wmalosslessdec: Check the remaining bits
* 4ab4116 avcodec/diracdec: Check numx/y
* d794d97 avcodec/cfhd: Increase minimum band dimension to 3
* 93534cd avcodec/indeo2: check ctab
* ca92ada avformat/swfdec: Fix inflate() error code check
* 815a443 avcodec/rawdec: Fix bits_per_coded_sample checks

####external/toybox/
* 8361fbd make test_cmp caused the make invocation to exit with an error because the last test exited with nonzero status and the script preserved it. In the current context, that's counterproductive.
* 8cc325d Add comment so I don't undo and then redo a thing again.
* 7fc7db1 Remove a chunk of copied header that hasn't been upated in a while.
* 299d438 Add openro() and WARN_ONLY flag so xopen() and friends can warn without exiting.
* 0c8a66e Switch help.c from #ifdef to if()

####frameworks/av/
* f0d4e25 stagefright: Add support for loading a custom OMXPlugin
* f18e008 av: Use project pathmap
* f932039 camera: allow device to append camera parameters

####frameworks/base/
* e6048de SystemUI: fix MediaProjection cast crash
* 0ad7e01 Adding back pdf_printer_media_sizes for values-zh-rCN to accomodate mediasize_default
* 3af2037 telephony: SignalStrengh: Don't calculate a LTE snr if the srq is invalid
* 033ef3c PackageManager: allow build-time disabling of components
* 2b87873 Port: Wake on plug (1/2)
* 8629f64 Framework: Forward port ADB over network (Part 2 of 2)
* b019020 Also dump widget options in 'dumpsys appwidget'.
* ee02605 Treat default value that wasn't found as empty value.
* 4247758 PackageManager: Restrict system packages to protected storage
* a530878 Vectone UK (MNC01) considered non-roaming on T-Mobile (MNC30)
* d63f4cd Lycamobile (MNC04) considered non-roaming on Vodafone (MNC01)
* 5f55c93 Vectone/Delight (MNC07) considered non-roaming on NOS (MNC03)
* c647cfd Noverca (MNC07) considered non-romaing on TIM (MNC01)
* 72b36d4 Tele2 considered non-roaming on T-Mo
* 0a84702 Saunalahti considered non-roaming on Elisa
* 7ff3d87 National Roaming: Allow T-Mobile AT (MNC03) to roam on 3 AT (MNC10) in Austria
* a553ffb Allow 3 AT (mnc05) to roam on T-Mobile in Austria
* 92706a1 Added Non-Roaming for carrier BSNL in UP East and WEST INDIA
* 093bf08 core: added national roaming info for Spring Mobil in Sweden...
* e11197f core: added national roaming info for Tesco Mobile in Ireland.
* cc67851 National roaming info for 3 in Ireland
* 3e781af National roaming info for Drei in Austria
* d2b91ae base: added national roaming info for Play in Poland
* 0ad89b0 Allow override of DUN settings
* e15ac84 Camera: Longshot with Burst Functionality.
* bdad272 androidfw: Fix CMSDK resource handling on N
* 6d6bb0a aapt: Fix compiler warning (clobbered by longjmp)
* 6eaa6c2 aapt: add check for untranslatable "string-array"s
* 5f018c6 aapt: Use a std::map instead of a SortedVector
* 8d99304 aapt: Speed up the style pruning
* 3824bf1 androidfw: Allow package ID to be overriden at runtime
* f5798d0 Allow permissions to be granted via whitelisted signatures
* aa3c749 systemui: Fix compilation
* f3844b1 WindowManager: Add clearPrivateFlags
* 91bd5bd SettingsProvider : Add functions for delimited strings
* 51c18bd pm: Use /system/bin/sh instead of /bin/sh
* 7f22c08 fix: fw: Utilize CMSettings for specific buttons settings.
* 96f278e FIX: fw: Move Secure settings to CMSettings
* 706c298 Compilation fixes
* 88d2b38 Framework : Move System settings to CMSettings
* 33e3ebc fw: Move NAVBAR_LEFT_IN_LANDSCAPE to CMSettings.
* a99cb66 fw: Move STATUS_BAR_SHOW_WEATHER to CMSettings.
* 7a06047 fw: Move DOUBLE_TAP_SLEEP_GESTURE to CMSettings.
* 7579e78 SystemUI: double tap to sleep improvements
* 90db50d SystemUI: add quick settings pull down with one finger
* df89e13 LEDs Brightness: Update the slider for M
* 586621b fw: Move Notification LEDs settings to CMSettings
* ddd3417 PowerManager: don't pass NULL pointers to power HAL
* f7db40d fw: Move battery light settings to CMSettings.
* 2bd0c80 fw: Move Secure settings to CMSettings
* fa46fc8 Port "Option to hide Adb notification icon (2/2)"
* b1bac10 ambient display: Fix volume key music control
* 533d280 SystemUI: small optimization for notification icon numbers
* 8fb8186 Do not check mHomePressed on HOME in interceptKeyBeforeDispatching
* cb3d560 Only go HOME if screen is fully awake
* 69e1c89 Properly clean up when setting new InputFilter.
* e67c90d Settings: Don't attempt to forward writes from System -> Secure.
* 5da49e7 Fix comment block in Settings declaration, breaks checkapi
* 2e82059 Enable Buttons and Status Bar settings Multi-user enabled
* a85a97d GlobalActions: Always add power off option to power menu
* 61a8e3d SystemUI: add Weather display to status bar header
* c3e436b SystemUI: make clock and time clickable in statusbar
* e9ea558 Left handed navbar during landscape mode
* a5a3280 systemui: Forward-port notification counters
* 7cfdb53 Power menu customizations [1/2]
* 4822555 core: Update PREVENT_POWER_KEY permission for M
* dc0ae2e Camera : allow camera to use power key as shutter
* 39057cb Framework: Generic Blacklist support (4 of 5)
* be8de6f SystemUI: Add global reboot option
* 4daf733 SystemUI : Port forward statusbar brightness control
* 4041b18 Runtime toggle of navbar
* eaaaeaf Rotation related corrections
* 1109344 Add overlay option for Settings.System.ACCELEROMETER_ROTATION_ANGLES
* 3ce2361 Configurable 0, 90, 180 and 270 degree rotation
* deadac8 Forward port 'Swap volume buttons' (1/3)
* da2d47b framework: port IME selector notification toggle (2/2)
* 1875943 Keyguard: Fix scramblepin logic.
* e47721e Keyguard: Don't disable visibility when scrambling pin.
* bf1a5bd Keyguard: Add option to scramble pin layout when unlocking (2/2).
* 8d5dec1 fw: Utilize CMSettings for specific buttons settings.
* 6a20063 Buttons: Allow setting default long-press app switch behavior
* 9a8a326 Camera button support
* 761ec6e If a wake key is disabled by the user, do not wake from doze.
* b5dfcff Android Policy: handle volume key event as wake key when preference is set
* c3d2697 Cleanup button wake settings (2/2)
* 34c7067 fw/base: allow home button to wake device [1/2]
* 5b252b5 Framework: Forward port Long press back to kill app (2/2)
* dd72488 Fix volume key music controls and wake up
* 0d405f2 Settings: Forward Port Volume Long Press Skip Tracks (1/2)
* 69b00f3 Framework: Volume key cursor control (1/2)
* 457ee37 SystemUI: Add double tap to sleep gesture
* d17a0dc lights: Make sure the lights are out
* 331bd53 batteryservice: Use Alpha channel for segmented LED power level
* 0d92ac3 batteryservice: Add support for segmented power LEDs
* c899728 Lights Modes: Avoid regular values updates
* 9122afd Multiple LEDs [3/3]: Illumination Bars support
* 99d0e00 Let liblights adjust the brightness of LEDs while previewing it
* dbd1479 LEDs Brightness [2/2]: Lights notifications brightness support
* 35f358f framework: add config_ledCanPulse overlay setting
* a8dc970 Lights with Screen On [1/2]: Optional allowment of lights
* f7e5352 PowerManagerService: Fix updating of mUserActivitySummary
* 1f4dc11 power: Disable keyboard/button lights while dozing/dreaming
* 53ab0dc [1/2] frameworks/base: Battery and Notification Lights
* f2e7ace Add PowerManager integration for button and keyboard backlight.
* f340494 Fix the default value for long press on home.
* c2e4ebc display: Don't enable keyboard lights when dozing
* e91fdac Support GESTURE_SENSOR input device type with GestureService
* d9cbcd0 Dispatch keys to a device specific key handler
* 22e5d9f keyboard: re-add code to detect lid state and handle lights
* 6f999a3 input: Forward-port support for chained input filters
* aa6922c Hardware key custom rebinding (1/2)
* 621e883 Camera: Don't throw exceptions when value pairs have spaces in them
* 8f9a0c2 Reintroduce button-backlight (and respective inactivity timeout)
* 56a489e androidfw: STFU
* cccd3b5 services: Kick off to CMSystemServer for external service init.
* 9120417 Add broadcast and query API for AudioSource.HOTWORD.
* 7db6b02 perf: Add plumbing for PerformanceManager
* d3611ef themes: Import ThemeConfig, ThemeInfo, and ThemeVersion
* b11bb39 Telephony: Add getLteOnGsmMode() method (1/2)
* 556bed2 LockPatternUtils: Make settings getter and setters protected
* ec89a4f admin: Restore requireSecureKeyguard interface.
* 09602d1 cm: Add private copy of Palette
* bf110da androidfw: Declare and load cmsdk resource package w/ id.
* 17b53b3 Add Profiles.
* a066b0d Merge "Keyguard: Replace "Emergency" to "Emergency call""

####frameworks/native/
* 3ffe7e2 sensor: Skip additional permission request checks
* cdc89a1 Graphics: Avoid vulkan libs access if vulkan is disabled
* f2ac155 surfaceflinger: Clean up use of QC extended API

####frameworks/opt/datetimepicker/
* c6eafb2 Datetimepicker: Fix 'Done' text clipping in DatePickerDialog
* 69dca76 [1/2] DateTimePicker: Add ability to set Month Title layout offset
* 9c8af47 Datetimepicker: Account for RTL locales when formulating Day labels
* db5b13f DateTimePicker: Add facilities to customize MonthView's appearance

####frameworks/opt/net/ims/
* e240d25 Promotion of atel.lnx.2.0-00007.

####frameworks/opt/telephony/
* d36b7bb Promotion of atel.lnx.2.0-00007.
* 5adeb9a Telephony: Generic Blacklist support (5 of 5)
* f1655ce Config to display 14 digit IMEI(Ignore Check Digit)
* 69af41a Telephony: Add getLteOnGsmMode() method (2/2)

####packages/apps/AudioFX/
* d4ff380 AudioFX: Resync with AOSP translations

####packages/apps/Dialer/
* 6d83a7a Promotion of atel.lnx.2.0-00007.
* 9d57b97 IMS: CallLogs:FR33084_VoWiFi_Phonebook
* fbc87c0 Merge "IMS-VT: Do not toggle full screen mode when not in video call." into atel.lnx.2.0-dev
* 4ef8c10 Merge "IMS: Check ConferDialer config according to subscriptions" into atel.lnx.2.0-dev

####packages/apps/Eleven/
* da1629d eleven: Runtime permissions
* 43d13ea eleven: cm-14.0 time

####packages/providers/TelephonyProvider/
* ce65a64 TelephonyProvider: Fix Default APN Preference Overlay on 1st Boot
* d19cc0e telephony: Add support for choosing a default APN

####packages/services/Telecomm/
* 282b325 Promotion of atel.lnx.2.0-00007.
* 68385f5 IMS: CallLogs:FR33084_VoWiFi_Phonebook

####packages/services/Telephony/
* aa26148 Promotion of atel.lnx.2.0-00007.
* 37ebddd Phone: Enable LTE for GSM LTE phones (part I)

####prebuilts/cmsdk/
* 874451b cmsdk: Add preliminary API for level 7

####system/bt/
* 5d2ed64 Promotion of bt.lnx.2.1-00006.
* 21b4b82 bt: Remove extra parenthesis

####system/core/
* 65f3300 mkbootimg: add 32K 64K and 128K pagesizes

####system/qcom/
* 7bebb68 Implement wifi_qsap_set_tx_power

####system/sepolicy/
* 51b93e4 sepolicy: Allow su by apps on userdebug_or_eng
* 0a0bc2c sepolicy: Declare QTI attribute
* 76662e2 sepolicy: We need to declare before referencing

####system/vold/
* 265a16e Switch to BoringSSL crypto.
* 4165397 vold: Don't include cryptfs in minivold
* 8d2513a vold: Export main function of vdc correctly
* f0cca15 vold: Correct base header paths
* 6c103e2 vold: fs: Fix build errors
* 32ecab2 vold: Allow reset after shutdown
* d062cc6 vold: Fix tool paths for minivold
* ed2b257 vold: skip first disk change when converting MBR to GPT
* ba256c0 Fix the group permissions of the sdcard root.
* 236f982 minivold: Use libblkid for readMetadata
* 5aa2643 vold: Mount ext4/f2fs portable storage with sdcard_posix context
* 94ae9ae vold: Honor mount options for f2fs partitions
* b42295e Fix mounting ext4 adopted storage
* 0f356c2 vold ext4/f2fs: do not use dirsync if we're mounting adopted storage
* f12015b cryptfs: Set HW FDE flags when building libvold
* d2dd37d Also change emulated device id separator from comma to underscore
* f1149c5 vold: dont't use commas in device names
* 933a5d8 vold: Native NTFS kernel driver support
* 0f07cdd vold: Fix fsck on public volumes
* 05dd528 vold: Fix native exfat driver support
* d4d14c2 vold: Native exfat driver support
* 08153c3 f2fs: Fix kMkfsPath to match location of CM binary
* 9cfc144 minivold: Build as static library for linkage into recovery
* 2a66452 vold: Fix crash on startup
* 907b601 Don't try to unmount ASEC and FUSE paths in recovery
* cf14197 Do not overwrite existing metadata with empty values
* 3a93f49 vold: Honor mount options for ext4 partitions
* 55982f4 vold: Support internal storage partitions
* 1141e53 vold: add support for more filesystems for public storage
* b005c89 vold: minivold for recovery
* f3bf116 vold: Add linkage for fs_mgr changes

####vendor/cm/
* 52ffa56 cm: New CMSDK API level 7 - Guava
* 4992d38 cm: Update projects and overlays
* 5b98d78 sepolicy: More cleanups for N
* a3765ca hax: Disable system-api generation
* 21e414a cm: Build CMParts
* 960c4f4 cm: Add partner makefile
* 79fa59b extract_utils: Add flag to disable pinning

####vendor/cmsdk/
* aac8bdc cmsdk: Introduce API level 7 - Guava
* fe3b9f0 cmsdk: Reenable permissions

####vendor/codeaurora/telephony/
* 433298d Promotion of atel.lnx.2.0-00007.
* e941de4 IMS: CallLogs:FR33084_VoWiFi_Phonebook

####vendor/qcom/opensource/bluetooth/
* b7280ad Disable 'hid' app

####CRDroid Android Nougat source changes of 09-04-2016 End.

09-03-2016
====================

####CRDroid Android Nougat source changes of 09-03-2016:

####android/
* 597e99f cm: Revenge of CMParts

####build/
* ca5d6a5 NDE63D

####device/qcom/sepolicy/
* 32cb8b3 Merge "Update security policy for audioserver"

####external/ffmpeg/
* 17035c8 lavc/mjpegdec: Do not skip reading quantization tables.

####external/toybox/
* 7528a96 Move genericish function to lib.

####frameworks/base/
* e9b89c1 Keyguard: Replace "Emergency" to "Emergency call"
* 6a306bf IMS: Update MISSED_IMS_TYPE and MISSED_WIFI_TYPE calls in DB
* fbaad49 Merge "Send intent onLaunch of StatusBar in IntentTile"

####frameworks/opt/telephony/
* a5c4045 Fix to send initial attach apn
* a4be199 Merge "Broadcast onSubscriptionChange notification when display name and display number are  updated" into atel.lnx.2.0-dev
* c4a26bb Merge "IMS: Pass phoneId to ImsManager when getting the ImsService" into atel.lnx.2.0-dev

####packages/apps/CMParts/
* 7c2c583 cmparts: Bring in CMSettings switch helpers
* 66dbbd5 cmparts: Privacy Guard settings
* f6d04e4 CMPARTS NECROMANCY

####packages/apps/Contacts/
* d877188 Contacts: fix the config mechanism for presence

####packages/apps/Dialer/
* 78a7fbd IMS-VT: Do not toggle full screen mode when not in video call.
* cb43780 Merge changes I6dd82ca9,I310bcbf0 into atel.lnx.2.0-dev
* 6ef6096 Merge "Dialer: add video call capability check based on PresenceService" into atel.lnx.2.0-dev

####packages/apps/Settings/
* dd1e5d1 [2/2] Settings: Privacy Guard

####packages/apps/SetupWizard/
* 83f8afa SetupWizard: Updates for N
* 615f709 [TEMP]: SetupWizard: Remove themeChange from configChanges

####system/core/
* 3a66fa1 healthd: dock battery
* 18248b1 Switch fs_mgr and adb to libcrypto_utils.
* 64ef267 Add libcrypto_utils.
* af68e49 adb: improve display of transfer rate.
* e9d5d48 Fix clang-tidy performance warnings in syste/core.
* 37c95e3 adb: add missing newline when printing transfer rate.
* e9c4cba adb: fix output of `sync -l`
* f6d51cd adb: fix fd leak when shell fails to create a thread.
* d28cb2b adb: Check for alternate shell paths
* 4eb09ce Use RECOVERY_PRE_COMMAND before calling __reboot() recovery
* 22d3b10 unpackbootimg: turn into a python script
* 929fe24 healthd: Fix libhealthd.qcom build
* c292bbb libsdcard: Add libpackagelistparser as static dependency
* 55be9fb fix "init: Bring back support for arbitrary chargermode cmdlines"
* 45bdd45 init: vendor_init: Remove duplicated {
* ccdf402 init: Move property_get_bool to c++
* 028d05f mkbootimg: add support for --dt
* 1a31d49 init: Add missing include
* f5d775a healthd: Add DASH charger type
* 21027e8 healthd: Write to blink file to fix LED
* 9e25e75 debuggerd: add CM version to tombstones
* 98cac29 healthd: Fix NO_CHARGER_LED
* a788773 healthd: Allow devices to opt-out of enabling charger LED
* 6401c73 healthd: Rename default QCOM libhealthd library
* 99915f9 init: Fix derp in property name for rebooting to charger hook
* 000b83f init: Add a hook to turn a shutdown into a reboot
* 27c103d init: Add property_get_bool
* c45e40f Add optional target-specific LD_PRELOAD to environment
* d50223f healthd: use timerfd if dev alarm not exist
* e5aa3f8 fs_mgr: BLKGETSIZE causes memory corruption
* f0f2942 Software-accelerated Pixel Flinger
* 84b10bc healthd: Reduce permissions needed for alarm tracking
* a2fc21a healthd: Reboot to Android when off mode charger timer expires
* 2f4b814 healthd: Separate power off alarm implementation into MSM specific HAL
* 80f693d healthd: Support alarm in power off charging mode
* 08cded5 charger: Show all charger animations
* e6f51ac fastboot: add -R, --reboot switch
* 79930b8 Add vendor hook to handle_control_message
* 08b1219 fs_mgr: Change f2fs path
* bbf8c38 adb: host: Provide better sideload status
* e4d57fb healthd: Actually use correct common backlight function
* 6516d5c healthd: Call common backlight function
* f310993 init: Allow targets to ignore the ro.revision property
* 49cd6e7 set /system/etc/init.d/* permissions
* 55517e1 init: create symlinks to mtd block device nodes
* 54e0268 init: define BOARD_CHARGING_CMDLINE parameters
* ce5a7c3 init: Bring back support for arbitrary chargermode cmdlines
* 33502bd init: Allow devices to use user-space tools to set ro.serialno
* 01a9832 init: add detection of charging mode
* 99cf735 camera: Add L-compatible camera feature enums
* 90f62ec sdcard: Allow building as a static library
* 7893159 core: Add some static libraries
* 8d5deee healthd: Stop logspam
* ceb4adc healthd: Disable the RTC wakeup timer
* a1f8da8 healthd: fix LED color on 100%
* fdccadf healthd: more descriptive LED path opening error message
* 61aaf15 healthd: remove useless goto in charger mode
* c49e011 Healthd: charger: allow override of LED/BACKLIGHT paths
* 4208313 Core: fix compile issue of healthd.`
* 98b70c4 charger: allow home button to wake
* 4ae3b56 healthd: charger: Add tricolor led to indicate battery capacity
* be285f5 toolbox: new applet restart
* 00b1b8d ueventd: Add bootdevice links support for selinux
* 5f5d081 libutils: Improve support for POSIX timers
* 413aa13 Update permissions to the superuser binary
* 50cf759 Set gateway properties for being accessible in DataCallResponse
* da5eaf5 healthd: charger: Increase unplugged shutdown time to 5s
* 480593f Fix build break for multiple definition
* 690ddfa adb: Fix compilation issue
* dff4761 init: Make restorecon_recursive work for /data/
* 50279b4 init.rc: Import CM's init rc
* ff6444a init: update recovery when enabled in settings
* f6d968b adbd: Disable "adb root" by system property (2/3)
* cf98116 init: Add vendor-specific initialization hooks.
* da69f53 Rename libext2_uuid -> libext2_uuid_static lib
* c7829b5 fs_mgr: When formating f2fs volumes, respect the length parameter
* 39f5dea fs_mgr: When formating ext4 volumes, respect the length parameter
* 2bf54d3 fs_mgr: zram: allow specifying stream count
* 97fa4f0 fs_mgr: Skip filesystem check unless fs_type matches
* c5ca7e8 fs_mgr: Add fs_mgr_get_entry_for_mount_point_after to header
* 37adfb9 logcat: Map '-C' to 'logcat -v color'
* 795a2d7 cutils: Add support for ioprio cgroup
* 8e5f862 Forward-port mkbootimg / unpackbootimg support
* fd059bd init: Add support for reading contents from a raw partition
* 6789148 init: update ownership of LED blink file

####system/extras/
* 1653edc Switch to BoringSSL for crypto.

####vendor/cm/
* 9b4114e vendor: cm: Updates for CM-14.0
* 7561d19 extract_utils: Fix device online check

####vendor/cmsdk/
* 197a49b cmsdk: Add shared strings for lights and PG

####CRDroid Android Nougat source changes of 09-03-2016 End.

09-02-2016
====================

####CRDroid Android Nougat source changes of 09-02-2016:

####android/
* 0d07d7c cm: Add local manifest for CAF staging

####build/
* a1fa003 NDE63C

####device/qcom/sepolicy/
* 5534b5a Update security policy for audioserver
* c0f45a2 sepolicy: Allow access to dsp_device from hbtp service
* 94cec10 Merge "voiceprint: enable voiceprint feature"
* 072c8a2 Merge "sepolicy:perfd.te Allow access to /dev/cpu_dma_latency."

####external/libnfc-nxp/
* 978e1ce Stop "LLC length mis-match" log spam

####frameworks/av/
* 3473280 MediaRecorderClient: Fix binder dereference while connecting to camera
* e0b0a36 Merge "MediaRecorder: Handle 24-hour timelapse duration" into av-aosp.lnx.2.0-dev
* 5d4197d MediaRecorder: Handle 24-hour timelapse duration

####frameworks/base/
* 7228565 Send intent onLaunch of StatusBar in IntentTile
* d0a8d55 Do not display sim absent when sim info is not available.
* e3e145a Merge "Tether: fix bt-pan and wlan0 timing issue"

####frameworks/native/
* aee75f7 libgui: Provide M-compatible sensors ABI

####frameworks/opt/telephony/
* ba2ba07 IMS: Pass phoneId to ImsManager when getting the ImsService
* fcebd04 Broadcast onSubscriptionChange notification when display name and display number are  updated
* a5a90f6 MSIM: Fix to handle timeout related finish response
* bd9b5d2 Merge "Fix the roaming searching text display in standby screen" into atel.lnx.2.0-dev

####hardware/qcom/wlan-caf/
* 5b6c7fe wcnss_service: Fix build fail when WCNSS_QMI_OSS is defined

####hardware/ril-caf/
* f77a171 ril: Add support for selecting RIL version 11
* 5e826a7 librilutils: Relocate pb-generated objects to their expected path
* fabc1ce rild: Don't use the clientId argument with non-qcom hardware

####packages/apps/Bluetooth/
* 4a256cd bluetooth: Broadcast battery status
* a2e6ba1 Add epub to the list of filetypes to get and send
* 6e6d5c8 Bluetooth: fix opp NPE
* 132e5d1 Bluetooth: handle opening incoming APK files
* d886ba7 Ensure synchronized access of JNI callback object
* baec2be Fix to avoid JNI crashes
* 6809b7d Bluetooth: Clean duplicated READ_CONTACTS permission
* 650eca0 Bluetooth: The item disappears after open it in Bluetooth received.
* 9aa9766 Bluetooth: Create Custom Intent to avoid Force close.
* 58cf885 Bluetooth-OPP:Reduce Looper time to 100 MS .
* d5cdb52 Orientation change fix for tranfer history popup. Add entry for mp3 and archived file formats.

####packages/apps/CarrierConfig/
* 71c423c Promotion of android_ui.lnx.2.1-00003.

####packages/apps/CellBroadcastReceiver/
* 8e5be33 DUT displays CB messages Twice in the messaging APP

####packages/apps/Contacts/
* 35e2c69 Promotion of android_ui.lnx.2.1-00003.

####packages/apps/ContactsCommon/
* 7e6f325 Promotion of android_ui.lnx.2.1-00003.

####packages/apps/Dialer/
* e443d81 IMS: Check ConferDialer config according to subscriptions
* 13d8b4a Dialer: Add call/data usage Timer in Dialer setting
* f5ad429 InCallUI: customize video call UI
* 8cb34a6 Dialer: add video call capability check based on PresenceService
* e1daacd InCallUI: Incall timer overlap while upgrade
* 1369e9f Merge "Dialer: WFC: Add wifi call features." into atel.lnx.2.0-dev
* 2d7a58a Merge "Dialer: Fix FC issue and mismatch string in CalllogActivity" into atel.lnx.2.0-dev

####packages/apps/Email/
* 2aaa8e9 Promotion of android_ui.lnx.2.1-00003.

####packages/apps/Settings/
* e97389a Settings: Hide Development settings when it is turned off
* cb8e4da Developer Options: launch the Development app
* d4cb35a One does not simply become a Developer
* f99a8b7 Add Modver to Settings.
* 97217f6 Add package overlay support for carrier
* dfed444 Hide ims apns for operator
* 9c51294 settings: Add developer setting for root access
* be2abcb Add CMSDK depdendency
* 50878ce Promotion of android_ui.lnx.2.1-00003.
* d0f1365 Revert "Telephony(MSIM): Support to launch SimSettings from vendor space"

####packages/apps/UnifiedEmail/
* 4c3f1ff Promotion of android_ui.lnx.2.1-00003.
* d362d50 UnifiledEmail: Email force close issue when Discarding an email

####packages/providers/TelephonyProvider/
* ce42c64 Fix apn restore issue for multi-sim.
* 599aec9 Promotion of android_ui.lnx.2.1-00003.

####packages/services/Telephony/
* 1182b38 Fix the width of number editable box shows too narrow
* d9a35dc MSIM: Set the SIM as default OutgoingPhoneAccount when single SIM is inserted
* 7f3fa51 Fix pluse code is unable to show for CDMA MO call
* c31a5d0 Telephony: control if Voicemail address changeable or not
* 9bbcf55 Merge "Ussd: hide error message returned from network" into atel.lnx.2.0-dev
* 585d1d2 Merge "TeleService: Do not destroy the FdnSetting when rotating screen" into atel.lnx.2.0-dev

####CRDroid Android Nougat source changes of 09-02-2016 End.

09-01-2016
====================

####Device specific Changes of 09-01-2016 Start:

####Device/Quark/
* da33ea0 Quark: Disable SOUND_TRIGGER not working

####Vendor/Quark/
* 0c66396 Quark: Don't push not used app

####Device specific Changes of 09-01-2016 End.

***

####CRDroid Android Nougat source changes of 09-01-2016:

####android/
* 4f78f79 cm: Restructure manifests

####art/
* 7300ad4 Pass the right class loader when inlining.

####build/
* 529f432 NDE63B
* 58d263c NDE63
* 7059ecc merge in nyc-dr1-release history after reset to nyc-dr1-dev
* 18da38c NBD90W
* 2b41208 Update comments around PLATFORM_SECURITY_LEVEL (nyc-dev) Bug: 29881091
* d6c83b7 Update Security String to 2016-10-05 to Platform and CTS for October Security Updates (rebased)
* baa9303 Update Security String to 2016-10-01 to platform and CTS for October Security
* 622c267 merge in nyc-bugfix-release history after reset to nyc-dev
* 80fbf8c NBD90V
* a178721 Update comments around PLATFORM_SECURITY_LEVEL (nyc-dev) Bug: 29881091
* 7c44cd2 Update Security String to 2016-10-05 to Platform and CTS for October Security Updates (rebased)
* 7c98a41 Update Security String to 2016-10-01 to platform and CTS for October Security
* 6f89234 NDE62
* c882ff3 merge in nyc-dr1-release history after reset to nyc-dr1-dev

####device/qcom/sepolicy/
* d488897 Merge "sepolicy: Policy for graphics vulkan"
* e74eba4 voiceprint: enable voiceprint feature
* 7ab7c87 sepolicy: msm8960: Remove DR_AP_Service from file_contexts
* 70bf950 sepolicy: Re-add legacy IOP rules
* 75060a1 wcnss: Fix I40eeb6895f1c5550813bf8b4182e33f9a4dc5dfd
* 1d2f767 wcnss: Fix annoying warning when ptt looks for its log dir
* d9d55d0 msm8937: Fix labeling of the cache and FRP partitions
* 2541d16 sepolicy: fix mm-qcamerad permission for persist.camera* properties
* 9d2a24f msm8974: Fix mm-qcamerad denial
* 36e6b8a sepolicy: allow gatekeeperd to access firmware_files (ex. kmota)
* 19c0a8b sepolicy: Label boot/recovery/cache partitions
* 342476e sepolicy: add missing fdAlbum type_transition
* eab4397 Add SELinux support for factory reset protection
* f19c2b2 thermal: Fix labeling the thermal sockets
* 9461e2f msm8226: label cache partition
* 3aaeece msm8916/common: Fix various issues
* 1866713 msm8960: set labels on block devices
* 27f078f sepolicy: Include CM+QCOM SEpolicy
* a5e05d2 sepolicy: Add cache_block_device for msm8974 devices
* 959d336 Do not include common SE policies automatically
* f2ce603 uncrypt needs to write to the BCB
* 6b6b261 common: remove duplicate
* d029aef sepolicy: Allow apps to read battery status
* c243ce6 camera: Fix domain socket labeling
* d55e0d6 mediaserver: Fix access to perflock (thermal)
* eba6ea5 Correct executable bit for source files

####external/icu/
* b84156a merge in nyc-dr1-release history after reset to nyc-dr1-dev
* 64801af Changed Turkish translation for Cyprus, cts tests
* 745f26a Changed Turkish translation for Cyprus, generated binaries
* 649ea10 Changed Turkish translation for Cyprus, source only
* d50e760 Merge "Changed Turkish translation for Cyprus, cts tests" into nyc-dev am: cce1a28e18
* 89f22e5 Changed Turkish translation for Cyprus, cts tests am: 32157fee31
* 64477e6 Merge "Changed Turkish translation for Cyprus, generated binaries" into nyc-dev am: 5337ae98b1
* 1ca3b5f Changed Turkish translation for Cyprus, generated binaries am: 08c953593d
* 98f0ea4 Changed Turkish translation for Cyprus, source only am: 95b7682bab
* cce1a28 Merge "Changed Turkish translation for Cyprus, cts tests" into nyc-dev
* 5337ae9 Merge "Changed Turkish translation for Cyprus, generated binaries" into nyc-dev

####external/libnetfilter_conntrack/
* 771a11b conntrack: Fix Clang errors

####external/okhttp/
* 4eda954 okhttp: Get tcmiface off the boot classpath

####external/skia/
* 7ce7ff6 skia: Use TARGET_HAVE_QC_PERF to enable QCPERF
* 30ae072 Fix rewinding bug in SkJpegCodec (cherry picked from Skia)

####external/wpa_supplicant_8/
* 8035997 wpa_supplicant: Remove unnecessary QMI linkage
* 04d2d49 wpa_supplicant_conf: Let devices provide their own template
* d1ecc9a Fix dependencies
* 2fd0d2c eap: Don't force reassociation when getting the identity and handshakes are in progress
* f02582a eap_peer: Make the QMI EAP proxy a standalone lib
* 803ba0a Revert "p2p: Add p2p_no_group_iface flag to p2p conf file"
* 44f1000 Promotion of wlan-aosp-service.lnx.2.0-00003.
* aa06895 Merge changes Id9b2361e,I616fcc75 into wlan-aosp-service.lnx.2.0-dev
* 0500a73 Merge "wpa_supplicant: Add wps_disabled parameter to network block" into wlan-aosp-service.lnx.2.0-dev

####frameworks/av/
* 063c96d Camera3: don't let dequeueBuffer block indefinitely
* 3f1c6d1 MediaPlayerService: allow next player to be NULL
* 6b9e494 AudioFlinger: Account for frames dropped in suspend mode
* 60a3e68 AudioFlinger: Prevent offload underrun during active playback
* c4c6ccc Fix build breakage caused by commit 940829f69b52d6038db66a9c727534636ecc456d.
* 97cbb2d Add EFFECT_CMD_SET_PARAM parameter checking
* f19f97e soundtrigger: add size check on sound model and recogntion data
* 24f0663 MediaPlayerService: avoid invalid static cast
* c4ff129 better validation lengths of strings in ID3 tags
* 3717882 SoftMPEG4: Check the buffer size before writing the reference frame.
* b1dc310 merge in nyc-bugfix-release history after reset to nyc-dev
* ab58457 Revert "mediacodec: minijail: disable exporting policy files"
* f62a2b6 MediaPlayerService: allow next player to be NULL
* 28055a7 Fix build breakage caused by commit 940829f69b52d6038db66a9c727534636ecc456d.
* d705d85 Add EFFECT_CMD_SET_PARAM parameter checking
* 84c6abf soundtrigger: add size check on sound model and recogntion data
* 11833ac MediaPlayerService: avoid invalid static cast
* 23bc140 better validation lengths of strings in ID3 tags
* 2d1f61f SoftMPEG4: Check the buffer size before writing the reference frame.
* 03ee28b merge in nyc-dr1-release history after reset to nyc-dr1-dev

####frameworks/base/
* 0ac6a8c merge in nyc-dr1-release history after reset to nyc-dr1-dev
* d609fd1 MSIM: Provide voice pref selection in qucksettings.
* ab119de Merge "SystemUI: Fix SystemUI FC issue"
* ff374d4 Canada AGNSS settings update
* 2e18d19 Promotion of android-framework.lnx.2.0-00005.
* 40bdc5e Merge "SystemUI: Fix for display datatype icon while in roaming"
* 1fdcab0 Merge "Display H icon for HSPA RAT's"
* 79894a4 Merge "Bluetooth: Use correct previous state while moving to STATE_OFF"
* d36606e Bluetooth: Use correct previous state while moving to STATE_OFF
* bc63ed8 SystemUI: Fix for display datatype icon while in roaming
* 11aeb8d Display H icon for HSPA RAT's
* ba9ada2 Add support for LTE, LTE+ data icons display.
* bd8f37de MSIM: Restrict data activity change to listeners with matching subId
* ecf7fd3 Merge "Revert "Add Radio Tech support when search PLMN""
* b439040 Properly close fd backing a MemoryIntArray
* 6c7bda6 Backup system QS tiles DO NOT MERGE
* 628bf23 Sanity check ICMP6 router advertisement packets
* 8da0528 update shared libraries for system apps
* a8a8675 Cherry pick TextureView fixes
* 6f761da Eliminate next-alarm-clock broadcast flapping
* 496a581 DO NOT MERGE -- Fix finishing activity in non-focused stack
* ed42959 Make sure IME focus is synced to View focus
* 086ec0f Fix double status bar icons
* d7789d0 Force AlertDialogLayout to have gravity start|top
* 535eb07 ChooserActivity: Cannot start app that the icon overflows the layout
* 37e9867 FloatingActionMode: Fix screen coordinates.
* b341e02 Set up view state before attaching, jump drawables if needed
* 33c9b5f Fixed a bug where notifications could reappear
* 7f5d46a Fixed a bug where the headsup would be stuck disappearing
* c662295 Enforce consistent sizes for arrays in SpannableStringInternal
* 5a5b2a49 DO NOT MERGE -- Correctly finish activity in non-focused stack
* d7a94a8 Fix vulnerability in LockSettings service
* 97a619d DO NOT MERGE: Clean up when recycling a pid with a pending launch
* 9e96728 Limit capabilities of a11y gesture dispatch.
* 9b0ae9f Process: Fix communication with zygote.
* 2b76483 Merge "SystemUI: Fix Signal Level Incorrect issue"
* 1d482ed DO NOT MERGE: Fix vulnerability where large GPS XTRA data can be injected. -Can potentially crash system with OOM. Bug: 29555864
* 6ced050 Bind fingerprint when we start authentication
* f3608c9 merge in nyc-bugfix-release history after reset to nyc-dev
* 2570531 docs: Typo fix in multi-window docs am: 0b423e5eae
* 38ba968 Fix vulnerability in LockSettings service
* d244887 DO NOT MERGE: Clean up when recycling a pid with a pending launch
* d9a7562 Limit capabilities of a11y gesture dispatch.
* c8a462e Process: Fix communication with zygote.
* 3b3374b Merge "Bind fingerprint when we start authentication" into nyc-bugfix-release
* 0b423e5 docs: Typo fix in multi-window docs
* d3f5908 Merge "docs: Fixing formatting problem" into nyc-dev am: 9499478c80
* 2834332 docs: Fixing formatting problem am: 6f29c2091c
* 9499478 Merge "docs: Fixing formatting problem" into nyc-dev
* 72bbe47 docs: fixing gpu debugger redirect b/31227713 am: 780395fd85
* f864893 merge in nyc-dr1-release history after reset to nyc-dr1-dev

####frameworks/native/
* 0746959 Promotion of android-framework.lnx.2.0-00005.
* 7406fdd native: Use project pathmap
* f50c4b5 Support forcing all screenshots into a CPU consumer
* 6882c90 Bring back support for glReadPixels screenshot path
* a0cb151 surfaceflinger: odd hw rotation (90/270) patch for swapping width/height
* af3ae11 libbinder: allow devices to disable ashmem size tracking
* 066aa86 surfaceflinger: blur compilation fixes
* c49ea30 SurfaceFlinger: Native changes to add blur effect
* 60efde7 surfaceflinger: Add support for secondary color matrix
* 30bc76d Fix xxhdpi 3072 heap sizes
* 9ca91d6 Fix xxxhdpi 3072 heap sizes
* 6e4bdcd dalvik: rework 3 and 4-GB dalvik heap configurations
* cc0da27 Add dalvik heap/hwui overrides for xxxhdpi phone with 4096MB RAM
* 1ac2842 Add dalvik heap/hwui overrides for xxhdpi phone with 3072MB RAM
* 1cad5d0 native: Restore VM memory overrides
* 689aa6a Add dalvik heap override for xxxhdpi phone
* aa2cc0f Add HWUI overrides for xxxhdpi phone
* 6bf469f dumpstate: add CM version to output
* 6581eea Fixed stylus eraser being rejected by palm rejection
* 18c874d sensor: Allow devices to skip the permission request
* f6d4ddf libgui: Don't assign handle to NULL after free is common
* 624ca1d libgui: Don't assign handle to NULL after free
* 6484426 surfaceflinger: Reimplement hwrotation
* 4f3d112 update app ops
* 7b902d6 native: dock battery
* 9196beb Support WAKE flag in keyboard layouts
* 60ed2d5 input: Add option to toggle pointer icon when using stylus(3/3)
* 09fa0fc Fix for landscape thumbnail images on GLES11RenderEngine
* 0ae4c1f Forward port 'Swap volume buttons' (2/3)
* af4ae1f inputflinger: disable touch input while using a stylus
* 4ae98b8 Add GESTURE_SENSOR input source
* 14796cc inputflinger: Add gesture sensor support
* 7bb82ef RenderEngine: remove warning "using EGL_IMG_context_priority"
* d018e9c libEGL: allow devices to workaround Google bug 10194508
* f2d2486 Revert "egl: Remove old tuna BGRA vs RGBA workaround."
* fd0ff25 exynos4: getphys implementation on buffermanager for samsung omx
* a08cb88 ServiceManager: Allow system services running as secondary users to add services
* f369622 ServiceManager: Restore basic uid check
* 34248f4 merge in nyc-bugfix-release history after reset to nyc-dev
* 6b19f00 ServiceManager: Allow system services running as secondary users to add services
* e7d5681 ServiceManager: Restore basic uid check

####frameworks/opt/chips/
* fe2b8c3 Fix couldn't delete all selected recipients
* 1df2ea6 Fix RecipientEntry.ENTRY_TYPE_SIZE to correct value
* 293db24 Add support for auto completion of group recipients

####frameworks/opt/net/wifi/
* 3205f8c wifi: Stop spamming logs
* 0f38186 Null check before accessing AP objects
* d3f227c wifi: support devices with SoftAp that don't require firmware reload
* 1c7b2b9 WifiController: fix high perf lock sometimes not respected
* 92a1fa7 VenueNameElement: fix off-by-one enum bounds check
* 2c82860 ANQPFactory: catch all potential parsing errors
* 773ef67 merge in nyc-bugfix-release history after reset to nyc-dev
* 5a6c3b4 VenueNameElement: fix off-by-one enum bounds check

####frameworks/opt/telephony/
* 6a481aa Promotion of atel.lnx.2.0-00006.
* 2133f68 Merge "IMS: Fix CF notification when enable through MMI code" into atel.lnx.2.0-dev

####hardware/libhardware/
* 1a2852c power: Add support for camera preview in powerHAL
* e78c761 power: Add missing ,
* ab37c4f audio: add set_parameters for listen hal
* fc7bb99 LEDs Brightness: Update the comment indications
* 0dd854e LEDs Brightness: Add the libhardware comment indications
* 6565a2f Multiple LEDs [1/3]: Illumination Bars support
* 7c8a56c remote_submix: Fix resampler and channel conversion
* 265522d lights: Adding keypad alt/shift LED light IDs
* 8fac03c Add Nfc HAL module ID for NXP NCI PN54x chips
* 5fb9b0e gralloc: added exynos4 specific usage bits
* c84ba0d audio: Add audio amplifier HAL
* fd473cc power: Add new power hints

####hardware/libhardware_legacy/
* 27b227d libhardware_legacy: Add MSM specific flags, devices and channels.
* 9fbc9b0 wifi: add semco for Samsung BCM43569
* 85a0d2c wifi: add a new "loading" state
* 9b8e6be wifi: add suport for WIFI_EXT_MODULE
* cefca82 uevent: Allow multiple uevent listeners from the same process
* a5e1f0e wifi: add support for semcosh nvram
* 45a9b39 wifi: fix samsung wifi logic
* ef4f85f wifi: Add support for AP module args
* d362600 wifi: Choose correct nvram file on samsung hardware
* be23ef2 audio: Make getPresentationPosition pure virtual
* e6e11ab wifi: support adding p2p0 when starting wpa_supplicant
* 59563c2 wifi: generalize ensure_config_file_exists()

####hardware/qcom/wlan-caf/
* a98eb7f wifi-hal: stop the UMAC logspam
* 787c3e2 wifi-hal: Only try LOWI once
* 09d97ce wcnss_service: Migrate from QMI to QCCI
* 7690f62 wcnss_service: Deal with mdm-detect too
* 43ffbd6 wcnss_qmi: Allow targets to provide custom libwcnss_qmi
* f6a3f7a wcnss_qmi: Generate a fixed random mac address if the NV doesn't provide one
* a62c08b wcnss: Build and dlopen wcnss_qmi_client as a shared library
* 34b0398 wcnss-service: Additional format support
* a8c2e11 wcnss-service: Additional guard on QMI support
* 30a3838 wlan-caf: Add guard makefile

####hardware/ril/
* 916e84e Replace variable-length arrays on stack with malloc.
* 09a5823 merge in nyc-bugfix-release history after reset to nyc-dev
* f1f2724 Replace variable-length arrays on stack with malloc.

####hardware/ril-caf/
* 868886d ril-caf: Add guard makefile
* 05a7fe4 libril: allow board to provide libril

####packages/apps/CellBroadcastReceiver/
* b444130 Promotion of atel.lnx.2.0-00006.

####packages/apps/Contacts/
* 401ce19 Fix FC when drag delete call log to split screen
* ae7589f Fix contact number display uncomplete in split screen

####packages/apps/Dialer/
* f417613 Promotion of atel.lnx.2.0-00006.
* 7f6e414 [Cherry-pick] Use the correct handleMmi function
* 11cd7b7 MSIM: Dismiss pending dialog on incoming call notification.
* d4f577c Dialer: add Chinese strings for IMS call
* 741190c Dialer: Fix FC issue and mismatch string in CalllogActivity
* 05a8c8a [Cherry-pick] Use the correct handleMmi function am: a1e500b29a
* ed1f20a Dialer: WFC: Add wifi call features.
* a1e500b [Cherry-pick] Use the correct handleMmi function

####packages/apps/Email/
* 19df2a4 Limit account id and id to longs
* 9dd2158 merge in nyc-bugfix-release history after reset to nyc-dev
* 0bb048c Limit account id and id to longs

####packages/apps/Nfc/
* 8504d88 Revert "Stop building NXP stack."
* 04471b8 merge in nyc-dr1-release history after reset to nyc-dr1-dev

####packages/apps/Settings/
* 38ac360 merge in nyc-dr1-release history after reset to nyc-dr1-dev
* 3a973d6 Fix HotSpot bug:
* 54967fd Fix NullPointerException when refreshing wifi preferences.
* 662943f Remove preference "Searching for Wi-Fi networks..."
* 575e991 Fix multiple bluetooth devices bug
* b0c3b95 Merge ""QGP version" information should show in Settings" into android_ui.lnx.2.1-dev
* 4e86b61 Merge "Settings: Fix crash on WifiAdvancedSetting" into android_ui.lnx.2.1-dev

####packages/providers/TelephonyProvider/
* 6a33615 30481342: Security Vulnerability - TOCTOU in MmsProvider allows access to files as phone (radio) uid
* 3ecc580 merge in nyc-bugfix-release history after reset to nyc-dev
* ac80481 30481342: Security Vulnerability - TOCTOU in MmsProvider allows access to files as phone (radio) uid

####packages/services/Telecomm/
* 94f706a Use the Telecom lock in Telecom.Runnable

####packages/services/Telephony/
* 4f355ed Ussd: hide error message returned from network
* a9f132e Promotion of atel.lnx.2.0-00006.
* 5c52bd9 Merge "Fix data network type issue" into atel.lnx.2.0-dev

####prebuilts/tools/
* ea40469 merge in nyc-dr1-release history after reset to nyc-dr1-dev

####system/bt/
* 5ec103b Merge "Bluetooth: Enable backtrace for malloc and free functions" into bt.lnx.2.1-dev
* 62f2e88 Promotion of bt.lnx.2.1-00005.
* 30a8f58 audio_a2dp_hw: Always update frame counter in out_write
* ea06f02 Disable auto-pairing for hands-free devices

####system/core/
* e6784dc Promotion of android-framework.lnx.2.0-00005.
* 9544ee2 Fix vold vulnerability in FrameworkListener
* 740f764 merge in nyc-bugfix-release history after reset to nyc-dev
* bbceed5 Fix vold vulnerability in FrameworkListener

####system/media/
* 8f6ef07 effects: Add AUDIO_EFFECT_VENDOR_CONFIG_FILE2
* ba4ba1b audio_route: fix unsupported control types in audio_route_update_path
* 600f51c audio: Add helper method for PCM offload formats
* a0cbcf8 Camera: Prevent data size overflow
* 8188864 Camera metadata: Check for inconsistent data count
* d08e9b2 merge in nyc-bugfix-release history after reset to nyc-dev
* 35f705a Merge "Camera metadata: Check for inconsistent data count" into nyc-bugfix-release

####system/netd/
* 6280dc2 Promotion of android-framework.lnx.2.0-00005.
* 4d227f6 SoftapController: Move startSoftap default arg to declaration
* cad2dc8 SoftAP: Notificate the STA (dis)connect message.
* 356ffe2 netd: Don't build the QSAP SDK on Nexii
* d228c54 Networks: Implement network control for WLAN and cellular network

####system/qcom/
* ed3a0c2 qsap: Kill more logspam
* fc4e0df qsap: Put files in a sane location
* 31e1ef0 qsap: Don't log sensitive information

####vendor/cmsdk/
* fef2bd7 cmsdk: Invoke aapt with custom identifier
* d64ea16 cmsdk: Set directBootAware for CMSettingsProvider

####vendor/codeaurora/telephony/
* 47c5b0d IMS-VT: Add API to get modify call supported or not
* 42b02f1 Promotion of atel.lnx.2.0-00006.

####vendor/qcom/opensource/bluetooth/
* 15417af wipower: Only build a4wp if BSP is available
* 2889fb0 Automatic translation import
* 0059bc7 Automatic translation import
* 178b4fb Automatic translation import
* a8d47cc Automatic translation import
* 7f3de91 hiddTestApp: disable from launcher
* fb01fea Automatic translation import
* e2c610f Automatic translation import
* 708bbd5 Automatic translation import
* 193c947 Automatic translation import
* c1f0916 Automatic translation import
* cd94f6b Automatic translation import
* 8d02995 Automatic translation import
* 63f7025 Automatic translation import
* f306d1f BluetoothExt: Remove unused strings
* 36cc1f2 BluetoothExt: Update icon
* ee4a1b0 BluetoothExt: Clean unknown uses-feature field
* 2ce7da5 BluetoothExt: Cleanup CAF strings
* a6cc0c9 Add Material icon & app label
* 86ff10c Add makefile guard, this needs proprietary parts now.
* e1537f4 Automatic translation import
* 6e9d349 Automatic translation import
* b99300a Automatic translation import
* c6ca717 Automatic translation import
* 0b91694 Automatic translation import
* 93fdb7f Automatic translation import
* 540569f Automatic translation import
* 010d7b5 Automatic translation import
* b244edc Automatic translation import
* 51b4dd5 Automatic translation import
* 1fe46e1 Automatic translation import
* 263a3eb Automatic translation import
* a5cf797 Automatic translation import
* 03880cd Automatic translation import
* 008247a Automatic translation import
* 9812cd8 Automatic translation import
* dea09da Automatic translation import
* e484b04 Automatic translation import
* da93242 Automatic translation import
* f360abc Automatic translation import
* 3cdf797 Automatic translation import

####CRDroid Android Nougat source changes of 09-01-2016 End.

###[This Changelog was generated automatically Click here to see how](https://github.com/bhb27/scripts/blob/master/etc/changelog.sh)