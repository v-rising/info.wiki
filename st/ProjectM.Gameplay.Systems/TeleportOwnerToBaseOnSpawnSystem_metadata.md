Type: ProjectM.Gameplay.Systems.TeleportOwnerToBaseOnSpawnSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Systems.TeleportOwnerToBaseOnSpawnSystem/<>c__DisplayClass3_0
		ProjectM.Gameplay.Systems.TeleportOwnerToBaseOnSpawnSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_Teleport

	Field: _TeleportOwnerComponentQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _RespawnPointQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <>Teleport_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>Teleport_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x48
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00B86860
		Ram Offset 0x180b87460
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00B869F0
		Ram Offset 0x180b875f0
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
		File Offset 0x00B865F0
		Ram Offset 0x180b871f0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForTeleport_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00B86D40
		Ram Offset 0x180b87940
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_Teleport_RunWithoutJobSystem_0000166B$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00B865A0
		Ram Offset 0x180b871a0
		Virtual Method Slot: 65535
