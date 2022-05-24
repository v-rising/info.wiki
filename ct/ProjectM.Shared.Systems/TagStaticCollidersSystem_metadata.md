Type: ProjectM.Shared.Systems.TagStaticCollidersSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Shared.Systems.TagStaticCollidersSystem/<>c__DisplayClass1_0
		ProjectM.Shared.Systems.TagStaticCollidersSystem/<>c
		ProjectM.Shared.Systems.TagStaticCollidersSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
		ProjectM.Shared.Systems.TagStaticCollidersSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob1

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _SingletonEntityQuery_LoadToTargetWorld_7
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x48
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0279DD80
		Ram Offset 0x18279ef80
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0279DDC0
		Ram Offset 0x18279efc0
		Virtual Method Slot: 13

	Method: CheckIfStaticHierarchy:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0279D760
		Ram Offset 0x18279e960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: getParent
			Type: Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Parent>
			Default Value: 
		Parameter 2:
			Name: getStaticTileModel
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Tiles.StaticTileModel>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0279D900
		Ram Offset 0x18279eb00
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0279E2D0
		Ram Offset 0x18279f4d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0279E430
		Ram Offset 0x18279f630
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_000001D4$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0279D860
		Ram Offset 0x18279ea60
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob1_RunWithoutJobSystem_000001DB$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0279D8B0
		Ram Offset 0x18279eab0
		Virtual Method Slot: 65535
