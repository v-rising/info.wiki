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
		File Offset 0x04A3AEB0
		Ram Offset 0x184a3bab0
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04A3B080
		Ram Offset 0x184a3bc80
		Virtual Method Slot: 13

	Method: TryGetEquippableData:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04A3B360
		Ram Offset 0x184a3bf60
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
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x04A3AC00
		Ram Offset 0x184a3b800
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForEquipItemFromInventoryJob_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04A3B550
		Ram Offset 0x184a3c150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForTryGetEquippableData_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04A3B6E0
		Ram Offset 0x184a3c2e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_TryGetEquippableData_LambdaJob0_RunWithoutJobSystem_00000C43$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A3ABB0
		Ram Offset 0x184a3b7b0
		Virtual Method Slot: 65535
