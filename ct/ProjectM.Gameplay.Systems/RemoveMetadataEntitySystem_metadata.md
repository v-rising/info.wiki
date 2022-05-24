Type: ProjectM.Gameplay.RemoveMetadataEntitySystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.RemoveMetadataEntitySystem/<>c__DisplayClass3_0
		ProjectM.Gameplay.RemoveMetadataEntitySystem/ProjectM.Gameplay.<>c__DisplayClass_RemoveMetadataJob

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _EntityMetadataSystem
		Type: ProjectM.Gameplay.EntityMetadataSystem
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <>RemoveMetadataJob_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <>RemoveMetadataJob_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x40
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0248F380
		Ram Offset 0x182490580
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0248F400
		Ram Offset 0x182490600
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
		File Offset 0x0248F100
		Ram Offset 0x182490300
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForRemoveMetadataJob_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0248F5B0
		Ram Offset 0x1824907b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_RemoveMetadataJob_RunWithoutJobSystem_00000F8B$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0248F0B0
		Ram Offset 0x1824902b0
		Virtual Method Slot: 65535
