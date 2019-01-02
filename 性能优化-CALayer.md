# CALayer

```
Thread 1 Queue : com.apple.main-thread (serial)
#0	0x000000010aee19a3 in -[GDDwView drawRect:] at GDDwView.m:14
#1	0x000000011511fdc6 in -[UIView(CALayerDelegate) drawLayer:inContext:] ()
#2	0x000000010d668729 in -[CALayer drawInContext:] ()
#3	0x000000010d562f92 in CABackingStoreUpdate_ ()
#4	0x000000010d66f3e1 in ___ZN2CA5Layer8display_Ev_block_invoke ()
#5	0x000000010d66809b in -[CALayer _display] ()
#6	0x000000010d5e68ee in CA::Context::commit_transaction(CA::Transaction*) ()
#7	0x000000010d61d97e in CA::Transaction::commit() ()
#8	0x0000000114c512d0 in __34-[UIApplication _firstCommitBlock]_block_invoke_2 ()
#9	0x000000010c8ac62c in __CFRUNLOOP_IS_CALLING_OUT_TO_A_BLOCK__ ()
#10	0x000000010c8abde0 in __CFRunLoopDoBlocks ()
#11	0x000000010c8a6654 in __CFRunLoopRun ()
#12	0x000000010c8a5e11 in CFRunLoopRunSpecific ()
#13	0x00000001112101dd in GSEventRunModal ()
#14	0x0000000114c3681d in UIApplicationMain ()
#15	0x000000010aee0670 in main at main.m:14
```