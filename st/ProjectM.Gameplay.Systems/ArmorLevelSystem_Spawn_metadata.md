Type: ProjectM.Gameplay.Systems.ArmorLevelSystem_Spawn:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Systems.ArmorLevelSystem_Spawn/<>c__DisplayClass2_0
		ProjectM.Gameplay.Systems.ArmorLevelSystem_Spawn/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0

	Field: _ModificationSystem
		Type: ProjectM.ModificationSystem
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
		File Offset 0x00ED18A0
		Ram Offset 0x180ed24a0
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00ED1900
		Ram Offset 0x180ed2500
		Virtual Method Slot: 13

	Method: CreateEquipmentLevelChangedEvent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00ED12A0
		Ram Offset 0x180ed1ea0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: commandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 1:
			Name: user
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: buffTarget
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: equipment
			Type: ProjectM.Equipment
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
		File Offset 0x00ED1600
		Ram Offset 0x180ed2200
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00ED1BB0
		Ram Offset 0x180ed27b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_000010AA$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00ED15B0
		Ram Offset 0x180ed21b0
		Virtual Method Slot: 65535
