Type: ProjectM.AssignTeamColorSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.AssignTeamColorSystem/<>c__DisplayClass2_0
		ProjectM.AssignTeamColorSystem/ProjectM.<>c__DisplayClass_GetLocalTeam
		ProjectM.AssignTeamColorSystem/ProjectM.<>c__DisplayClass_SetHealthBarHudColor
		ProjectM.AssignTeamColorSystem/ProjectM.<>c__DisplayClass_SetCharacterHudColor

	Field: _LocalPlayerQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <>GetLocalTeam_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <>GetLocalTeam_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>SetHealthBarHudColor_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x40
		Has Default: False

	Field: <>SetHealthBarHudColor_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x50
		Has Default: False

	Field: <>SetCharacterHudColor_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x58
		Has Default: False

	Field: <>SetCharacterHudColor_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x68
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0072C760
		Ram Offset 0x18072d360
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0072C880
		Ram Offset 0x18072d480
		Virtual Method Slot: 13

	Method: GetLocalPlayer:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x0072BE30
		Ram Offset 0x18072ca30
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0072C080
		Ram Offset 0x18072cc80
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForGetLocalTeam_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0072CDC0
		Ram Offset 0x18072d9c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForSetHealthBarHudColor_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0072D120
		Ram Offset 0x18072dd20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForSetCharacterHudColor_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0072CF50
		Ram Offset 0x18072db50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_GetLocalTeam_RunWithoutJobSystem_000000FE$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0072BF90
		Ram Offset 0x18072cb90
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_SetHealthBarHudColor_RunWithoutJobSystem_00000107$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0072C030
		Ram Offset 0x18072cc30
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_SetCharacterHudColor_RunWithoutJobSystem_00000110$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0072BFE0
		Ram Offset 0x18072cbe0
		Virtual Method Slot: 65535
