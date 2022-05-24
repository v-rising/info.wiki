Type: ProjectM.Gameplay.EntityMetadataSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.EntityMetadataSystem/Metadata
		ProjectM.Gameplay.EntityMetadataSystem/<>c__DisplayClass8_0
		ProjectM.Gameplay.EntityMetadataSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0
		ProjectM.Gameplay.EntityMetadataSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob1

	Field: _QueryWithoutSceneTag
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _QueryWithSceneTag
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _ActiveMetadatas
		Type: Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,ProjectM.Gameplay.EntityMetadataSystem/Metadata>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x48
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x58
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x60
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x70
		Has Default: False

	Method: get_ActiveMetadatas:
		Accessibility: Public
		Return Type: Unity.Collections.NativeHashMap`2<Unity.Entities.Entity, ProjectM.Gameplay.EntityMetadataSystem/Metadata>
		File Offset 0x008D94C0
		Ram Offset 0x1808da0c0
		Virtual Method Slot: 65535

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x008D89F0
		Ram Offset 0x1808d95f0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x008D8A50
		Ram Offset 0x1808d9650
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x008D8A90
		Ram Offset 0x1808d9690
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
		File Offset 0x008D8800
		Ram Offset 0x1808d9400
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x008D9040
		Ram Offset 0x1808d9c40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x008D9280
		Ram Offset 0x1808d9e80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00000F63$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x008D8760
		Ram Offset 0x1808d9360
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob1_RunWithoutJobSystem_00000F6C$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x008D87B0
		Ram Offset 0x1808d93b0
		Virtual Method Slot: 65535
