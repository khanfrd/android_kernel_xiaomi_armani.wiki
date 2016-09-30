**Neon v8 [30/09/2016]:**
* Sync with armani-dev
* Added fsync on/off support
* Add Exfat support
* Disable tracing support
* JustArchi optimization back!
* Major cleanup in source :
* Remove msm hotplug (only intelli plug now)
* Removed Simple Thermal
* And added back franciscofranco thermal
* Removed zcache and stuff
* some other unnecessary changes
* And no more bootloop 
* Rest [Here](https://github.com/khanfrd/android_kernel_xiaomi_armani/commits/cm-13.0)

**Neon v7 [24/07/2016]:**
* Upstream to 3.4.112
* Add DroidDrive support
* Remove Fransisco thermal
* Add Simple Thermal by Sultanxda
* Add and enable ZCACHE/CLEANCACHE/ZBUD/KSM (Multi Zip)
* Add and enable BALANCE_ANON_FILE_RECLAIM (Multi Zip)
* USB fast charge (max limit to 1000mA)
* Add lz4 Cryptographic API 
* Enable unaligned memory access
* Add optimized SHA-256/224
* Add support for LZ4-compressed kernel
* Enable CRYPTO_SHA256_ARM 
* Enable memory resource controller swap extension
* Remove JustArchi optimization
* Use Os flag instead O2
* removed msm_hsic_host sensor_ind wakelock toggles
* Misc changes
* Rest [Here](https://github.com/khanfrd/android_kernel_xiaomi_armani/commits/cm-13.0)


**Neon v6 [22/04/2016]:**
* Sync With Armani Dev
* Zram Updates
* Major Cleanup in source
* Update Hotplugs (intelli/MSM) to latest from Neobuddy Shamu
* Remove Simple GPU Algorithm
* Add Adreno idler
* remove Powersuspend and moved to state notifier
* Tune and move boot script to system (now user can edit easily)
* Misc Updates
* Rest [Here](https://github.com/khanfrd/android_kernel_xiaomi_armani/commits/cm-13.0)

**Neon v5 [22/04/2016]:**
* Rebase on Latest CAF TAG LA.BF.1.1.3-01310-8x26.0
* Upstream to latest 3.4.111
* Moved to SaberMod 4.9 toolchain 
* Add franciscofranco Sound Control
* Savoca Kcal
* Add Doubletap2wake for ft5x06 only @thewisenerd
* Removed Process Reclaim
* Removed Adaptive LMK & Memory Pressure
* Misc Updates
* Rest [Here](https://github.com/khanfrd/android_kernel_xiaomi_armani/commits/cm-13.0)


**Neon v4 [23/02/2016]:**
* Rebase on Latest CAF TAG LA.BF.1.1.3_rb1.10
* Add franciscofranco thermal
* Cpufreq updates (check commits for details)
* Simple GPU Algorithm
* MSM Hotplug is back (Now both intelli/MSM is available)
* Remove Touch boost from Intelli Plug
* Add and Update Governors : Ondemand,Conservative,Impulse,smartmax and intellidemand
* Some Fixes
* Add Optimization From JustArchi
* Misc Updates
* Rest [Here](https://github.com/khanfrd/android_kernel_xiaomi_armani/commits/cm-13.0)


**Neon v3 [09/02/2016]:**
* Compile with Christopher Linaro GCC 5.2 Toolchain (Gonna Stick with it for a While)
* Sync Armani dev
* Add Yankdemand Yankactive Governors
* Fix off charge bug thanks to hemantbeast for headup
* Add & Switch to Intelli Plug for now
* Add WakeLock Toggle
* Add Adaptive LMK & Memory Pressure
* Process Reclaim
* Scheduler & Binder Updates
* LZ4 compression
* Tweak the custom boot script a little
* Some misc changes here and there
* Rest [Here](https://github.com/khanfrd/android_kernel_xiaomi_armani/commits/cm-13.0)


**Neon v2 [22/01/2016]:**
* Switch to SaberMod 5.3 toolchain for now
* Sync with newly Armani dev Cm-13.0 branch
* Rebase with latest CAF TAG LA.BF.1.1.3_rb1.8
* Upstream to 3.4.108 (will stick with this for now)
* Enable Neon Mode
* Rest [Here](https://github.com/khanfrd/android_kernel_xiaomi_armani/commits/cm-13.0)


**Neon v1 [16/01/2016]:**
* First Release
* Compile with Christopher83's Linaro GCC 4.9 Toolchain
* Based On Armani-dev CM-13.0 Brnach
* MSM Hotplug
* Upstream to 3.4.60
* Enable Arch Power and Gentle fair sleepers
* Add support for scheduling mmcqd on idle CPU
* Frandom
* Entropy tweaks and other optimization
* Rest [Here](https://github.com/khanfrd/android_kernel_xiaomi_armani/commits/cm-13.0)