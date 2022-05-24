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
		File Offset 0x0268EDB0
		Ram Offset 0x18268ffb0
		Virtual Method Slot: 13

	Method: IsInRange:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0268E710
		Ram Offset 0x18268f910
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
		File Offset 0x0268E5C0
		Ram Offset 0x18268f7c0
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
		File Offset 0x0268E8F0
		Ram Offset 0x18268faf0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0268FEF0
		Ram Offset 0x1826910f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRemove_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02690080
		Ram Offset 0x182691280
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForAggregateRadii_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0268FA10
		Ram Offset 0x182690c10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForAddNewFromVicinity_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0268F690
		Ram Offset 0x182690890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForCalculateAlertValues_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0268FBE0
		Ram Offset 0x182690de0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForSortAndSetTarget_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x026902B0
		Ram Offset 0x1826914b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_000000AA$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0268E6C0
		Ram Offset 0x18268f8c0
		Virtual Method Slot: 65535
