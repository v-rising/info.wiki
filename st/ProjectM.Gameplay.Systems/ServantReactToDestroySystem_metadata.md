Type: ProjectM.ServantReactToDestroySystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.ServantReactToDestroySystem/<>c__DisplayClass2_0
		ProjectM.ServantReactToDestroySystem/ProjectM.<>c__DisplayClass_ManageServantInventory
		ProjectM.ServantReactToDestroySystem/ProjectM.<>c__DisplayClass_KillServantWhenCoffinDestroyed

	Field: _GameDataSystem
		Type: ProjectM.GameDataSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <>ManageServantInventory_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <>ManageServantInventory_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <>KillServantWhenCoffinDestroyed_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>KillServantWhenCoffinDestroyed_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x48
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00D14A60
		Ram Offset 0x180d15660
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00D14AC0
		Ram Offset 0x180d156c0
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
		File Offset 0x00D14640
		Ram Offset 0x180d15240
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForManageServantInventory_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00D14FC0
		Ram Offset 0x180d15bc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForKillServantWhenCoffinDestroyed_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00D14E30
		Ram Offset 0x180d15a30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_KillServantWhenCoffinDestroyed_RunWithoutJobSystem_00000D9A$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D145F0
		Ram Offset 0x180d151f0
		Virtual Method Slot: 65535
