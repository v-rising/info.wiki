Type: ProjectM.CastleBuilding.CastleArea:
	Base Class: 
		System.ValueType

	Interfaces:
		System.IEquatable`1<ProjectM.CastleBuilding.CastleArea>

	Field: FromChunk
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Field: ChunkId
		Type: ProjectM.Terrain.ChunkSceneId
		Offset in Defining Type: 0x4
		Has Default: False

	Field: CastleAreaIndex
		Type: System.Byte
		Offset in Defining Type: 0x10
		Has Default: False

	Field: CastleAreaParentTileModel
		Type: ProjectM.NetworkedEntity
		Offset in Defining Type: 0x14
		Has Default: False

	Method: IsValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FBC9E0
		Ram Offset 0x180fbd5e0
		Virtual Method Slot: 65535

	Method: op_Equality:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FBCE50
		Ram Offset 0x180fbda50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: a
			Type: ProjectM.CastleBuilding.CastleArea
			Default Value: 
		Parameter 1:
			Name: b
			Type: ProjectM.CastleBuilding.CastleArea
			Default Value: 
	Method: op_Inequality:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FBCE80
		Ram Offset 0x180fbda80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: a
			Type: ProjectM.CastleBuilding.CastleArea
			Default Value: 
		Parameter 1:
			Name: b
			Type: ProjectM.CastleBuilding.CastleArea
			Default Value: 
	Method: GetHashCode:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00FBC980
		Ram Offset 0x180fbd580
		Virtual Method Slot: 2

	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FBC810
		Ram Offset 0x180fbd410
		Virtual Method Slot: 0

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FBC8B0
		Ram Offset 0x180fbd4b0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: ProjectM.CastleBuilding.CastleArea
			Default Value: 
	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00FBCA50
		Ram Offset 0x180fbd650
		Virtual Method Slot: 3

	Method: TryGetTeamForCastleArea:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FBCD20
		Ram Offset 0x180fbd920
		Virtual Method Slot: 65535

		Parameter 0:
			Name: castleArea
			Type: ProjectM.CastleBuilding.CastleArea
			Default Value: 
		Parameter 1:
			Name: teamsFromCastleArea
			Type: Unity.Collections.NativeHashMap`2<ProjectM.CastleBuilding.CastleArea, Unity.Entities.Entity>
			Default Value: 
		Parameter 2:
			Name: teamFromEntity
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Team>
			Default Value: 
		Parameter 3:
			Name: castleTeamEntity
			Type: Unity.Entities.Entity
			Default Value: 