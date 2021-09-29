GP2类型的EBS是很常用的AWS存储，但是有些相关问题还是要注意：
I/O取决于卷的大小，如果小于1TB会在高IO的程序消耗完配额后掉速，造成某些IO敏感的程序卡死。
特别是root分区里面，就特别容易出现相关状况。


1) pvs 2) vgs 3) lvs
vsa8698339:~ # pvs
  Couldn't find device with uuid 4cCF1y-7Xwh-UNii-RHf9-52iN-JtWl-5tLrqj.
  PV             VG             Fmt  Attr PSize   PFree
  /dev/nvme0n1p4 systemVG       lvm2 a--   31.50g     0
  /dev/nvme1n1   vg_2_lvm050033 lvm2 a--  370.00g 70.00g
  /dev/nvme2n1   vg_1_lvm050034 lvm2 a--  283.00g 58.00g
  /dev/nvme4n1   vg_2_lvm050033 lvm2 a--  370.00g 70.00g
  /dev/nvme6n1   vg_1_lvm050034 lvm2 a--  283.00g 58.00g
  [unknown]      vg_1_lvm050034 lvm2 a-m  283.00g 58.00g

10:18:57 AM tiny.wang@sap.com : vsa8698339:~ # vgs
  Couldn't find device with uuid 4cCF1y-7Xwh-UNii-RHf9-52iN-JtWl-5tLrqj.
  VG             #PV #LV #SN Attr   VSize   VFree
  systemVG         1   5   0 wz--n-  31.50g      0
  vg_1_lvm050034   3   1   0 wz-pn- 848.99g 173.99g
  vg_2_lvm050033   2   1   0 wz--n- 739.99g 139.99g

10:19:16 AM tiny.wang@sap.com : vsa8698339:~ # lvs
  Couldn't find device with uuid 4cCF1y-7Xwh-UNii-RHf9-52iN-JtWl-5tLrqj.
  LV           VG             Attr       LSize   Pool Origin Data%  Meta%  Move Log Cpy%Sync Convert
  LVRoot       systemVG       -wi-ao----   8.00g
  opt_bmc      systemVG       -wi-ao----   1.50g
  tmp          systemVG       -wi-ao----   4.00g
  usr_sap      systemVG       -wi-ao----  10.00g
  var          systemVG       -wi-ao----   8.00g
  lv_hana_data vg_1_lvm050034 -wi-----p- 675.00g
  lv_hana_log  vg_2_lvm050033 -wi-ao---- 600.00g