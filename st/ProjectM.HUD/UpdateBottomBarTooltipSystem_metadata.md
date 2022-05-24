Type: ProjectM.UI.UpdateBottomBarTooltipSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.UI.UpdateBottomBarTooltipSystem/<>c__DisplayClass2_0
		ProjectM.UI.UpdateBottomBarTooltipSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0

	Field: _UIDataSystem
		Type: ProjectM.UI.UIDataSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x30
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00FD2C50
		Ram Offset 0x180fd3850
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00FD2CB0
		Ram Offset 0x180fd38b0
		Virtual Method Slot: 13

	Method: ConveryIdToType:
		Accessibility: Private
		Return Type: ProjectM.UI.EmptyAbilityEntryTooltipType
		File Offset 0x00FD2720
		Ram Offset 0x180fd3320
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: System.Int32
			Default Value: 
	Method: GetEmptyAbilityBarSlotData:
		Accessibility: Private
		Return Type: ProjectM.UI.EmptyAbilityEntryTooltipData
		File Offset 0x00FD2760
		Ram Offset 0x180fd3360
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bottomBar
			Type: ProjectM.UI.BottomBarParent
			Default Value: 
		Parameter 1:
			Name: type
			Type: ProjectM.UI.EmptyAbilityEntryTooltipType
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
		File Offset 0x00FD29E0
		Ram Offset 0x180fd35e0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00FD54E0
		Ram Offset 0x180fd60e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_000001CF$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FD2990
		Ram Offset 0x180fd3590
		Virtual Method Slot: 65535
