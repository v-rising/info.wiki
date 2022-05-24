Type: ProjectM.AggroSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.AggroSystem/<>c__DisplayClass4_0
		ProjectM.AggroSystem/<>c
		ProjectM.AggroSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
		ProjectM.AggroSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
		ProjectM.AggroSystem/ProjectM.<>c__DisplayClass_Remove
		ProjectM.AggroSystem/ProjectM.<>c__DisplayClass_AddNewFromVicinity
		ProjectM.AggroSystem/ProjectM.<>c__DisplayClass_AddNewFromAlert
		ProjectM.AggroSystem/ProjectM.<>c__DisplayClass_CalculateAggroValues
		ProjectM.AggroSystem/ProjectM.<>c__DisplayClass_SortAndSetTarget

	Field: _ServerTimeAccessor
		Type: SingletonAccessor`1<ProjectM.ServerTime>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _DayNightCycleAccessor
		Type: SingletonAccessor`1<ProjectM.DayNightCycle>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _FactionLookupSystem
		Type: ProjectM.FactionLookupSystem
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x40
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x50
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x58
		Has Default: False

	Field: <>Remove_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x68
		Has Default: False

	Field: <>AddNewFromVicinity_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x78
		Has Default: False

	Field: <>AddNewFromAlert_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x88
		Has Default: False

	Field: <>CalculateAggroValues_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x98
		Has Default: False

	Field: <>SortAndSetTarget_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: _SingletonEntityQuery_DayNightCycle_0
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xB8
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02689230
		Ram Offset 0x18268a430
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x026892F0
		Ram Offset 0x18268a4f0
		Virtual Method Slot: 13

	Method: TryFindCurrentAggroTarget:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02689CA0
		Ram Offset 0x18268aea0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: currentTarget
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: aggroBuffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.AggroBuffer>
			Default Value: 
		Parameter 2:
			Name: result
			Type: ProjectM.AggroBuffer
			Default Value: 
	Method: GetTimeOfDay:
		Accessibility: Private
		Return Type: ProjectM.TimeOfDay
		File Offset 0x02688C30
		Ram Offset 0x182689e30
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x02688D80
		Ram Offset 0x182689f80
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0268A680
		Ram Offset 0x18268b880
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0268A810
		Ram Offset 0x18268ba10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRemove_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0268A9A0
		Ram Offset 0x18268bba0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForAddNewFromVicinity_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0268A030
		Ram Offset 0x18268b230
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForAddNewFromAlert_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02689DC0
		Ram Offset 0x18268afc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForCalculateAggroValues_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0268A370
		Ram Offset 0x18268b570
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForSortAndSetTarget_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0268ABA0
		Ram Offset 0x18268bda0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_0000002F$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02688D30
		Ram Offset 0x182689f30
		Virtual Method Slot: 65535
