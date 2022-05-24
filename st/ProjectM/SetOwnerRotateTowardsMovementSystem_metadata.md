Type: ProjectM.SetOwnerRotateTowardsMovementSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.SetOwnerRotateTowardsMovementSystem/Modification
		ProjectM.SetOwnerRotateTowardsMovementSystem/<>c__DisplayClass3_0
		ProjectM.SetOwnerRotateTowardsMovementSystem/ProjectM.<>c__DisplayClass_Spawn

	Field: _ModificationSystem
		Type: ProjectM.ModificationSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <>Spawn_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <>Spawn_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x30
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x048D6940
		Ram Offset 0x1848d7540
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x048D69A0
		Ram Offset 0x1848d75a0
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
		File Offset 0x048D6830
		Ram Offset 0x1848d7430
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForSpawn_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x048D6C20
		Ram Offset 0x1848d7820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_Spawn_RunWithoutJobSystem_00001413$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048D67E0
		Ram Offset 0x1848d73e0
		Virtual Method Slot: 65535
