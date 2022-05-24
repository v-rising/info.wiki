Type: ProjectM.EquipServantItemFromInventorySystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.EquipServantItemFromInventorySystem/<>c__DisplayClass4_0
		ProjectM.EquipServantItemFromInventorySystem/<>c__DisplayClass5_0
		ProjectM.EquipServantItemFromInventorySystem/ProjectM.<>c__DisplayClass_EquipServantItemFromInventoryJob
		ProjectM.EquipServantItemFromInventorySystem/ProjectM.<>c__DisplayClass_TryGetEquippableData_LambdaJob0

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

	Field: <>EquipServantItemFromInventoryJob_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x40
		Has Default: False

	Field: <>EquipServantItemFromInventoryJob_profilerMarker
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
		File Offset 0x02505710
		Ram Offset 0x182506910
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x025058E0
		Ram Offset 0x182506ae0
		Virtual Method Slot: 13

	Method: TryGetEquippableData:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02505BC0
		Ram Offset 0x182506dc0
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
		File Offset 0x02505460
		Ram Offset 0x182506660
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForEquipServantItemFromInventoryJob_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02505DB0
		Ram Offset 0x182506fb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForTryGetEquippableData_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02505F40
		Ram Offset 0x182507140
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_TryGetEquippableData_LambdaJob0_RunWithoutJobSystem_00000CAB$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02505410
		Ram Offset 0x182506610
		Virtual Method Slot: 65535
