Type: ProjectM.UI.AbilityBarParentBinderSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.UI.AbilityBarParentBinderSystem/SlotData
		ProjectM.UI.AbilityBarParentBinderSystem/<>c__DisplayClass9_0
		ProjectM.UI.AbilityBarParentBinderSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0

	Static Field: ENTRY_COUNT
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 8

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _UIDataSystem
		Type: ProjectM.UI.UIDataSystem
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <Entries>k__BackingField
		Type: System.Collections.Generic.List`1<ProjectM.UI.AbilityBarEntry/Data>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x40
		Has Default: False

	Method: get_Entries:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.UI.AbilityBarEntry/Data>
		File Offset 0x00C71F40
		Ram Offset 0x180c73140
		Virtual Method Slot: 65535

	Method: set_Entries:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C81A80
		Ram Offset 0x180c82c80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Collections.Generic.List`1<ProjectM.UI.AbilityBarEntry/Data>
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0254C090
		Ram Offset 0x18254d290
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0254C230
		Ram Offset 0x18254d430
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
		File Offset 0x0254BF80
		Ram Offset 0x18254d180
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0254C850
		Ram Offset 0x18254da50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_000001BC$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0254BF30
		Ram Offset 0x18254d130
		Virtual Method Slot: 65535
