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
		File Offset 0x01F84E80
		Ram Offset 0x181f86080
		Virtual Method Slot: 65535

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01F843B0
		Ram Offset 0x181f855b0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01F84410
		Ram Offset 0x181f85610
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01F84450
		Ram Offset 0x181f85650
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
		File Offset 0x01F841C0
		Ram Offset 0x181f853c0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01F84A00
		Ram Offset 0x181f85c00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01F84C40
		Ram Offset 0x181f85e40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00000F63$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F84120
		Ram Offset 0x181f85320
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob1_RunWithoutJobSystem_00000F6C$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F84170
		Ram Offset 0x181f85370
		Virtual Method Slot: 65535
