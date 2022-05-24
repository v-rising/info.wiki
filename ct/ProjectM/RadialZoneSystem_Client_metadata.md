Type: ProjectM.Gameplay.Scripting.RadialZoneSystem_Client:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Scripting.RadialZoneSystem_Client/SequenceData
		ProjectM.Gameplay.Scripting.RadialZoneSystem_Client/SequenceToPlayData
		ProjectM.Gameplay.Scripting.RadialZoneSystem_Client/<>c__DisplayClass6_0
		ProjectM.Gameplay.Scripting.RadialZoneSystem_Client/ProjectM.Gameplay.Scripting.<>c__DisplayClass_OnUpdate_LambdaJob0

	Field: _RadialZoneEntitiesQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _ActiveSequences
		Type: Unity.Collections.NativeList`1<ProjectM.Gameplay.Scripting.RadialZoneSystem_Client/SequenceData>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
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

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x028F6D20
		Ram Offset 0x1828f7f20
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x028F6EB0
		Ram Offset 0x1828f80b0
		Virtual Method Slot: 13

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x028F6E70
		Ram Offset 0x1828f8070
		Virtual Method Slot: 9

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x028F6A80
		Ram Offset 0x1828f7c80
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x028F7620
		Ram Offset 0x1828f8820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00002D83$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028F6A30
		Ram Offset 0x1828f7c30
		Virtual Method Slot: 65535
