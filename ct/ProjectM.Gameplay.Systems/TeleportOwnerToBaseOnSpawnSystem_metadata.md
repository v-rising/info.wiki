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
		File Offset 0x0229B120
		Ram Offset 0x18229c320
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0229B2B0
		Ram Offset 0x18229c4b0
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
		File Offset 0x0229AEB0
		Ram Offset 0x18229c0b0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForTeleport_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0229B600
		Ram Offset 0x18229c800
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_Teleport_RunWithoutJobSystem_0000166B$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0229AE60
		Ram Offset 0x18229c060
		Virtual Method Slot: 65535
