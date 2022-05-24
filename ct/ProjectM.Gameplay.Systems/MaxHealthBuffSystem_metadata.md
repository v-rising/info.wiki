Type: ProjectM.MaxHealthBuffSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.MaxHealthBuffSystem/MaxHealthBuffModification
		ProjectM.MaxHealthBuffSystem/<>c__DisplayClass5_0
		ProjectM.MaxHealthBuffSystem/ProjectM.<>c__DisplayClass_Spawn
		ProjectM.MaxHealthBuffSystem/ProjectM.<>c__DisplayClass_Destroy

	Field: _ModificationSystem
		Type: ProjectM.ModificationSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _BarrierSystem
		Type: ProjectM.PostUpdateBarrier
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _DestroyQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <>Spawn_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>Spawn_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x48
		Has Default: False

	Field: <>Destroy_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x50
		Has Default: False

	Field: <>Destroy_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x60
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x028E3A80
		Ram Offset 0x1828e4c80
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x028E3B20
		Ram Offset 0x1828e4d20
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
		File Offset 0x028E3720
		Ram Offset 0x1828e4920
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForSpawn_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x028E40B0
		Ram Offset 0x1828e52b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForDestroy_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x028E3EF0
		Ram Offset 0x1828e50f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_Spawn_RunWithoutJobSystem_00000422$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028E36D0
		Ram Offset 0x1828e48d0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_Destroy_RunWithoutJobSystem_0000042B$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028E3680
		Ram Offset 0x1828e4880
		Virtual Method Slot: 65535
