CLI]  DUMP-FW:ALL,ALL,0,KT_V-EPC_20.1.0_ALL_TOTAL_FW_VM_201030_100929.tar;

CLI]  DUMP-PKG:NEW,20.1.0,ALL,ALL,KT_V-EPC_20.1.0_MME_TOTAL_SW_DB_VMME_VM_201106_034636.tar,YES;

ACT-DB-EVOL;

 COPY-PKG;

INIT-NEW-PKG:CLS=OS,CLR;

DUMP-FW:ALL,ALL,1,KT_V-EPC_20.1.0_ALL_TOTAL_FW_VM_201030_100929.tar;

CLI] DUMP-PKG:NEWPT,20.1.0,DB,,BKUP_DB_KT_MME_XX_MMC_20.1.0.tar,NO;

   NEW sw2  이라면 :  sw1 의 기존 8개의 db 파일을 sw2 로 복사한다.

    cd /storage/pkg/sw1/db      
  cp -p DB0000_00004101.pld    /storage/pkg/sw2/db/DB0000_00004101.pld
  cp -p DB0000_00004103.pld    /storage/pkg/sw2/db/DB0000_00004103.pld
  cp -p DB0000_00004109.pld    /storage/pkg/sw2/db/DB0000_00004109.pld
  cp -p DB0000_00004255.pld    /storage/pkg/sw2/db/DB0000_00004255.pld
  cp -p DB0000_00004259.pld   /storage/pkg/sw2/db/DB0000_00004259.pld 
  cp -p DB0000_00004300.pld   /storage/pkg/sw2/db/DB0000_00004300.pld 
  cp -p DB0000_00004301.pld   /storage/pkg/sw2/db/DB0000_00004301.pld 
  cp -p DB0000_00004303.pld   /storage/pkg/sw2/db/DB0000_00004303.pld  

CLI] COPY-PKG;
CLI] INIT-NEW-PKG:OS, CLR;
