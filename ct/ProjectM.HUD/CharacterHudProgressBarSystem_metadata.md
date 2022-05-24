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
		File Offset 0x02711CA0
		Ram Offset 0x182712ea0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02711D40
		Ram Offset 0x182712f40
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02711D80
		Ram Offset 0x182712f80
		Virtual Method Slot: 13

	Method: PassesFilterRequirements:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x027120E0
		Ram Offset 0x1827132e0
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
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x027119A0
		Ram Offset 0x182712ba0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForClearCharacterHudProgressBarData_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02712310
		Ram Offset 0x182713510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForUpdateCharacterHudProgressBarData_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02712470
		Ram Offset 0x182713670
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_ClearCharacterHudProgressBarData_RunWithoutJobSystem_000003EB$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02711900
		Ram Offset 0x182712b00
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_UpdateCharacterHudProgressBarData_RunWithoutJobSystem_000003F4$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02711950
		Ram Offset 0x182712b50
		Virtual Method Slot: 65535
