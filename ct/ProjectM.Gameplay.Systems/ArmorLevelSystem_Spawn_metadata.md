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
		File Offset 0x026FBB70
		Ram Offset 0x1826fcd70
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x026FBBD0
		Ram Offset 0x1826fcdd0
		Virtual Method Slot: 13

	Method: CreateEquipmentLevelChangedEvent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x026FB570
		Ram Offset 0x1826fc770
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
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x026FB8D0
		Ram Offset 0x1826fcad0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x026FBE80
		Ram Offset 0x1826fd080
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_000010AA$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x026FB880
		Ram Offset 0x1826fca80
		Virtual Method Slot: 65535
