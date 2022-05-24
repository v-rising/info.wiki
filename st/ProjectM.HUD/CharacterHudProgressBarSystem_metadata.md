Type: ProjectM.UI.CharacterHudProgressBarSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.UI.CharacterHudProgressBarSystem/<>c__DisplayClass4_0
		ProjectM.UI.CharacterHudProgressBarSystem/<>c
		ProjectM.UI.CharacterHudProgressBarSystem/ProjectM.UI.<>c__DisplayClass_ClearCharacterHudProgressBarData
		ProjectM.UI.CharacterHudProgressBarSystem/ProjectM.UI.<>c__DisplayClass_UpdateCharacterHudProgressBarData

	Field: _UIDataSystem
		Type: ProjectM.UI.UIDataSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _CachedTeamsChecked
		Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <>ClearCharacterHudProgressBarData_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <>ClearCharacterHudProgressBarData_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x40
		Has Default: False

	Field: <>UpdateCharacterHudProgressBarData_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x48
		Has Default: False

	Field: <>UpdateCharacterHudProgressBarData_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x58
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00EE7A00
		Ram Offset 0x180ee8600
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00EE7AA0
		Ram Offset 0x180ee86a0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00EE7AE0
		Ram Offset 0x180ee86e0
		Virtual Method Slot: 13

	Method: PassesFilterRequirements:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00EE7E40
		Ram Offset 0x180ee8a40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamChecker
			Type: ProjectM.TeamCheckerMain
			Default Value: 
		Parameter 1:
			Name: localUserData
			Type: ProjectM.UI.UIDataSystem/LocalUserData
			Default Value: 
		Parameter 2:
			Name: useCharacterHudProgressBar
			Type: ProjectM.UI.UseCharacterHudProgressBar
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00EE7700
		Ram Offset 0x180ee8300
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForClearCharacterHudProgressBarData_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00EE8070
		Ram Offset 0x180ee8c70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForUpdateCharacterHudProgressBarData_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00EE81D0
		Ram Offset 0x180ee8dd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_ClearCharacterHudProgressBarData_RunWithoutJobSystem_000003EB$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00EE7660
		Ram Offset 0x180ee8260
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_UpdateCharacterHudProgressBarData_RunWithoutJobSystem_000003F4$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00EE76B0
		Ram Offset 0x180ee82b0
		Virtual Method Slot: 65535
