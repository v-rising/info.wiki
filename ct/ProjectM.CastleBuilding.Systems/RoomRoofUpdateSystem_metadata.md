Type: ProjectM.CastleBuilding.RoomRoofUpdateSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.CastleBuilding.RoomRoofUpdateSystem/RoomRoofKey
		ProjectM.CastleBuilding.RoomRoofUpdateSystem/RoomRoofValue
		ProjectM.CastleBuilding.RoomRoofUpdateSystem/UpdateRoofsJob
		ProjectM.CastleBuilding.RoomRoofUpdateSystem/<>c__DisplayClass8_0
		ProjectM.CastleBuilding.RoomRoofUpdateSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0
		ProjectM.CastleBuilding.RoomRoofUpdateSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob1

	Static Field: LinnCastleRoofHeightOffset
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: -0.4

	Field: _SpawnBarrier
		Type: Unity.Entities.EntityCommandBufferSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _DestroyBarrier
		Type: Unity.Entities.EntityCommandBufferSystem
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _GameDataSystem
		Type: ProjectM.GameDataSystem
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x30
		Has Default: False

	Field: RequireWalls
		Type: System.Boolean
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x40
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x50
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02CA16A0
		Ram Offset 0x182ca28a0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02CA17B0
		Ram Offset 0x182ca29b0
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02CA23A0
		Ram Offset 0x182ca35a0
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x02CA1400
		Ram Offset 0x182ca2600
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02CA20B0
		Ram Offset 0x182ca32b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02CA2240
		Ram Offset 0x182ca3440
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 