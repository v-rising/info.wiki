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
		File Offset 0x00E1E1A0
		Ram Offset 0x180e1f3a0
		Virtual Method Slot: 65535

	Method: set_CurrentSyncPoint:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03864DC0
		Ram Offset 0x183865fc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.ECBSyncPointId
			Default Value: 
	Method: TriggerFrameSyncPoint:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B69730
		Ram Offset 0x183b6a930
		Virtual Method Slot: 65535

		Parameter 0:
			Name: cause
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: TriggerHardSyncPoint:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B69770
		Ram Offset 0x183b6a970
		Virtual Method Slot: 65535

		Parameter 0:
			Name: cause
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03B69680
		Ram Offset 0x183b6a880
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03B696F0
		Ram Offset 0x183b6a8f0
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 4
