Type: ProjectM.AlertSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.AlertSystem/<>c__DisplayClass0_0
		ProjectM.AlertSystem/<>c
		ProjectM.AlertSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
		ProjectM.AlertSystem/ProjectM.<>c__DisplayClass_Remove
		ProjectM.AlertSystem/ProjectM.<>c__DisplayClass_AggregateRadii
		ProjectM.AlertSystem/ProjectM.<>c__DisplayClass_AddNewFromVicinity
		ProjectM.AlertSystem/ProjectM.<>c__DisplayClass_CalculateAlertValues
		ProjectM.AlertSystem/ProjectM.<>c__DisplayClass_SortAndSetTarget

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <>Remove_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <>AggregateRadii_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x40
		Has Default: False

	Field: <>AddNewFromVicinity_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x50
		Has Default: False

	Field: <>CalculateAlertValues_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x60
		Has Default: False

	Field: <>SortAndSetTarget_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x70
		Has Default: False

	Field: _SingletonEntityQuery_DayNightCycle_3
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x80
		Has Default: False

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00EA5530
		Ram Offset 0x180ea6130
		Virtual Method Slot: 13

	Method: IsInRange:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00EA4E90
		Ram Offset 0x180ea5a90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: gainAlertByVicinity
			Type: ProjectM.GainAlertByVicinity
			Default Value: 
		Parameter 1:
			Name: candidatePosition
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 2:
			Name: candidateAggroable
			Type: ProjectM.Aggroable
			Default Value: 
		Parameter 3:
			Name: consumerPosition
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 4:
			Name: consumerDirection
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: GetTimeOfDay:
		Accessibility: Private
		Return Type: ProjectM.TimeOfDay
		File Offset 0x00EA4D40
		Ram Offset 0x180ea5940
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
		File Offset 0x00EA5070
		Ram Offset 0x180ea5c70
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00EA6670
		Ram Offset 0x180ea7270
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRemove_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00EA6800
		Ram Offset 0x180ea7400
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForAggregateRadii_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00EA6190
		Ram Offset 0x180ea6d90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForAddNewFromVicinity_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00EA5E10
		Ram Offset 0x180ea6a10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForCalculateAlertValues_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00EA6360
		Ram Offset 0x180ea6f60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForSortAndSetTarget_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00EA6A30
		Ram Offset 0x180ea7630
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_000000AA$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00EA4E40
		Ram Offset 0x180ea5a40
		Virtual Method Slot: 65535
