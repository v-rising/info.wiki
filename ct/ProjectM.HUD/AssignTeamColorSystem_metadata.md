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
		File Offset 0x01CADF90
		Ram Offset 0x181caf190
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01CAE0B0
		Ram Offset 0x181caf2b0
		Virtual Method Slot: 13

	Method: GetLocalPlayer:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x01CAD660
		Ram Offset 0x181cae860
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x01CAD8B0
		Ram Offset 0x181caeab0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForGetLocalTeam_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01CAE5F0
		Ram Offset 0x181caf7f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForSetHealthBarHudColor_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01CAE950
		Ram Offset 0x181cafb50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForSetCharacterHudColor_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01CAE780
		Ram Offset 0x181caf980
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_GetLocalTeam_RunWithoutJobSystem_000000FE$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01CAD7C0
		Ram Offset 0x181cae9c0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_SetHealthBarHudColor_RunWithoutJobSystem_00000107$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01CAD860
		Ram Offset 0x181caea60
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_SetCharacterHudColor_RunWithoutJobSystem_00000110$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01CAD810
		Ram Offset 0x181caea10
		Virtual Method Slot: 65535
