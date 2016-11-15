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

###[This Changelog was generated automatically Click here to see how](https://github.com/bhb27/scripts/blob/master/etc/changelog.sh)