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
		File Offset 0x027CF3F0
		Ram Offset 0x1827d05f0
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x027CF450
		Ram Offset 0x1827d0650
		Virtual Method Slot: 13

	Method: ConveryIdToType:
		Accessibility: Private
		Return Type: ProjectM.UI.EmptyAbilityEntryTooltipType
		File Offset 0x027CEEC0
		Ram Offset 0x1827d00c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: System.Int32
			Default Value: 
	Method: GetEmptyAbilityBarSlotData:
		Accessibility: Private
		Return Type: ProjectM.UI.EmptyAbilityEntryTooltipData
		File Offset 0x027CEF00
		Ram Offset 0x1827d0100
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
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x027CF180
		Ram Offset 0x1827d0380
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x027D1C80
		Ram Offset 0x1827d2e80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_000001CF$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027CF130
		Ram Offset 0x1827d0330
		Virtual Method Slot: 65535
