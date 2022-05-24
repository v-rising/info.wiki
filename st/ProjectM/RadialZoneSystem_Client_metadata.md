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
		File Offset 0x04AFE390
		Ram Offset 0x184afef90
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04AFE520
		Ram Offset 0x184aff120
		Virtual Method Slot: 13

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04AFE4E0
		Ram Offset 0x184aff0e0
		Virtual Method Slot: 9

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x04AFE0F0
		Ram Offset 0x184afecf0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04AFEC90
		Ram Offset 0x184aff890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00002DB8$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AFE0A0
		Ram Offset 0x184afeca0
		Virtual Method Slot: 65535
