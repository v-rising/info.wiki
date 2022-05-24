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
		File Offset 0x0249C420
		Ram Offset 0x18249d620
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0249C480
		Ram Offset 0x18249d680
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
		File Offset 0x0249C000
		Ram Offset 0x18249d200
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForManageServantInventory_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0249C980
		Ram Offset 0x18249db80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForKillServantWhenCoffinDestroyed_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0249C7F0
		Ram Offset 0x18249d9f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_KillServantWhenCoffinDestroyed_RunWithoutJobSystem_00000D9A$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0249BFB0
		Ram Offset 0x18249d1b0
		Virtual Method Slot: 65535
