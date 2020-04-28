init初始化
[    6.571347] init: init first stage started!
[    6.579261] init: Using Android DT direct********ory /proc/device-tree/firmware/android/
[    6.592279] init: [libfs_mgr]fs_mgr_read_fstab_default(): failed to find device default fstab
[    6.748917] init: [libfs_mgr]Returning avb_handle with status: 0
[    6.756699] init: [libfs_mgr]Loading verity table: '1 /dev/block/platform/soc0/soc/2100000.aips-bus/219c000.usdhc/by-name/vendor_a /dev/block/platform/soc0/soc/2100000.aips-bus/219c000.usdhc/by-name/vendor_a 4096 4096 28199 28199 sha1 621636b8e1118765a4370f00d781e66d05fd8592 0c5e37d1d76972f5e7e5a771d0d329adec0b6669 10 use_fec_from_device /dev/block/platform/soc0/soc/2100000.aips-bus/219c000.usdhc/by-name/vendor_a fec_roots 2 fec_blocks 28423 fec_start 28423 restart_on_corruption ignore_zero_blocks'
[    6.833035] EXT4-fs (dm-1): mounted filesystem without journal. Opts: barrier=1,inode_readahead_blks=8
[    6.842660] init: [libfs_mgr]__mount(source=/dev/block/dm-1,target=/vendor,type=ext4)=0: Success
[    6.851716] init: Skipped setting INIT_AVB_VERSION (not in recovery mode)
[    6.858829] init: Loading SELinux policy
[    6.942588] SELinux:  Class process2 not defined in policy.
[    6.948996] SELinux:  Class infiniband_pkey not defined in policy.
[    6.955192] SELinux:  Class in****finiband_endport not defined in policy.
[    6.962063] SELinux: the above unknown classes and permissions will be denied
[    6.969250] SELinux:  policy capability network_peer_controls=1
[    6.975179] SELinux:  policy capability open_perms=1
[    6.980168] SELinux:  policy capability extended_socket_class=1
[    6.986095] SELinux:  policy capability always_check_network=0
[    6.991987] SELinux:  policy capability cgroup_seclabel=0
[    6.997393] SELinux:  policy capability nnp_nosuid_transition=0
[    7.194841] audit: type=1403 audit(946684817.430:2): policy loaded auid=4294967295 ses=4294967295
[    7.198889] selinux: SELinux: Loaded policy from /vendor/etc/selinux/precompiled_sepolicy
[    7.198889]
[    7.214324] audit: type=1404 audit(946684817.450:3): enforcing=1 old_enforcing=0 auid=4294967295 ses=4294967295
[    7.286411] selinux: SELinux: Loaded file_contexts

