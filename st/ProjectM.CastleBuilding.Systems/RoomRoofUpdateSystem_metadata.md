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
		File Offset 0x04BE5560
		Ram Offset 0x184be6160
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04BE5670
		Ram Offset 0x184be6270
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BE6260
		Ram Offset 0x184be6e60
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x04BE52C0
		Ram Offset 0x184be5ec0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04BE5F70
		Ram Offset 0x184be6b70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04BE6100
		Ram Offset 0x184be6d00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 