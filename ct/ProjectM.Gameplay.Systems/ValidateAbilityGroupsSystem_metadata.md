Type: ProjectM.Gameplay.ValidateAbilityGroupsSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.ValidateAbilityGroupsSystem/<>c__DisplayClass3_0
		ProjectM.Gameplay.ValidateAbilityGroupsSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _AbilityGroupSlotsQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _SingletonEntityQuery_ServerTime_17
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x50
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0290A410
		Ram Offset 0x18290b610
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0290A4D0
		Ram Offset 0x18290b6d0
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
		File Offset 0x0290A1C0
		Ram Offset 0x18290b3c0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0290A830
		Ram Offset 0x18290ba30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 