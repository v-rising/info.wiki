Type: ProjectM.EquipItemFromInventorySystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.EquipItemFromInventorySystem/<>c__DisplayClass4_0
		ProjectM.EquipItemFromInventorySystem/<>c__DisplayClass5_0
		ProjectM.EquipItemFromInventorySystem/ProjectM.<>c__DisplayClass_EquipItemFromInventoryJob
		ProjectM.EquipItemFromInventorySystem/ProjectM.<>c__DisplayClass_TryGetEquippableData_LambdaJob0

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _NetworkIdSystem
		Type: ProjectM.Network.NetworkIdSystem
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _EquipmentImpairedBuffs
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <>EquipItemFromInventoryJob_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x40
		Has Default: False

	Field: <>EquipItemFromInventoryJob_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x50
		Has Default: False

	Field: <>TryGetEquippableData_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x58
		Has Default: False

	Field: <>TryGetEquippableData_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x68
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02503400
		Ram Offset 0x182504600
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x025035D0
		Ram Offset 0x1825047d0
		Virtual Method Slot: 13

	Method: TryGetEquippableData:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x025038B0
		Ram Offset 0x182504ab0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: equipmentId
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 1:
			Name: equippableData
			Type: ProjectM.EquippableData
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
		File Offset 0x02503150
		Ram Offset 0x182504350
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForEquipItemFromInventoryJob_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02503AA0
		Ram Offset 0x182504ca0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForTryGetEquippableData_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02503C30
		Ram Offset 0x182504e30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_TryGetEquippableData_LambdaJob0_RunWithoutJobSystem_00000C43$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02503100
		Ram Offset 0x182504300
		Virtual Method Slot: 65535
