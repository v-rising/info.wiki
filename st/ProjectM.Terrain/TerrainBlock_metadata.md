Type: ProjectM.Terrain.TerrainBlock:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		ProjectM.Terrain.IRawBlock
		ProjectM.Terrain.ICornerOwner
		Unity.Entities.IConvertGameObjectToEntity

	Static Field: C1_Coord
		Type: Unity.Mathematics.int2
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: C2_Coord
		Type: Unity.Mathematics.int2
		Offset in Defining Type: 0x8
		Has Default: False

	Static Field: C3_Coord
		Type: Unity.Mathematics.int2
		Offset in Defining Type: 0x10
		Has Default: False

	Static Field: C4_Coord
		Type: Unity.Mathematics.int2
		Offset in Defining Type: 0x18
		Has Default: False

	Field: GridSize
		Type: ProjectM.Terrain.GridSize
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Corner1
		Type: ProjectM.Terrain.BlockCornerConfiguration
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: Corner2
		Type: ProjectM.Terrain.BlockCornerConfiguration
		Offset in Defining Type: 0x28
		Has Default: False

	Field: Corner3
		Type: ProjectM.Terrain.BlockCornerConfiguration
		Offset in Defining Type: 0x34
		Has Default: False

	Field: Corner4
		Type: ProjectM.Terrain.BlockCornerConfiguration
		Offset in Defining Type: 0x40
		Has Default: False

	Field: SpawnRateFactor
		Type: System.Single
		Offset in Defining Type: 0x4C
		Has Default: False

	Method: ProjectM.Terrain.IRawBlock.get_GridSize:
		Accessibility: Private
		Return Type: ProjectM.Terrain.GridSize
		File Offset 0x005DA200
		Ram Offset 0x1805dae00
		Virtual Method Slot: 4

	Method: ProjectM.Terrain.IRawBlock.get_Corner1:
		Accessibility: Private
		Return Type: ProjectM.Terrain.BlockCornerConfiguration
		File Offset 0x00D929E0
		Ram Offset 0x180d935e0
		Virtual Method Slot: 5

	Method: ProjectM.Terrain.IRawBlock.get_Corner2:
		Accessibility: Private
		Return Type: ProjectM.Terrain.BlockCornerConfiguration
		File Offset 0x00BE0F40
		Ram Offset 0x180be1b40
		Virtual Method Slot: 6

	Method: ProjectM.Terrain.IRawBlock.get_Corner3:
		Accessibility: Private
		Return Type: ProjectM.Terrain.BlockCornerConfiguration
		File Offset 0x01119D60
		Ram Offset 0x18111a960
		Virtual Method Slot: 7

	Method: ProjectM.Terrain.IRawBlock.get_Corner4:
		Accessibility: Private
		Return Type: ProjectM.Terrain.BlockCornerConfiguration
		File Offset 0x01119D80
		Ram Offset 0x18111a980
		Virtual Method Slot: 8

	Method: SetCornerType:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01119DA0
		Ram Offset 0x18111a9a0
		Virtual Method Slot: 10

		Parameter 0:
			Name: corner
			Type: Unity.Mathematics.int2
			Default Value: 
		Parameter 1:
			Name: cornerData
			Type: ProjectM.Terrain.BlockCornerConfiguration
			Default Value: 
	Method: IsValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01119D10
		Ram Offset 0x18111a910
		Virtual Method Slot: 9

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01119C90
		Ram Offset 0x18111a890
		Virtual Method Slot: 11

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: dstManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01119FE0
		Ram Offset 0x18111abe0
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01119F30
		Ram Offset 0x18111ab30
		Virtual Method Slot: 65535
