Type: ProjectM.ECBSyncPointManager:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Field: <CurrentSyncPoint>k__BackingField
		Type: ProjectM.ECBSyncPointId
		Offset in Defining Type: 0x18
		Has Default: False

	Method: get_CurrentSyncPoint:
		Accessibility: Public
		Return Type: ProjectM.ECBSyncPointId
		File Offset 0x00D4CE10
		Ram Offset 0x180d4da10
		Virtual Method Slot: 65535

	Method: set_CurrentSyncPoint:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01D29D00
		Ram Offset 0x181d2a900
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.ECBSyncPointId
			Default Value: 
	Method: TriggerFrameSyncPoint:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x020055A0
		Ram Offset 0x1820061a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: cause
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: TriggerHardSyncPoint:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x020055E0
		Ram Offset 0x1820061e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: cause
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x020054F0
		Ram Offset 0x1820060f0
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02005560
		Ram Offset 0x182006160
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 4
