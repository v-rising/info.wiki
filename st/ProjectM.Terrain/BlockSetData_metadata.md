Type: ProjectM.Terrain.BlockSetData:
	Base Class: 
		UnityEngine.ScriptableObject

	Interfaces:

	Nested Types:
		ProjectM.Terrain.BlockSetData/ReorderableArray_TileTypes

	Field: SerializedVersion
		Type: System.Int32
		Offset in Defining Type: 0x18
		Has Default: False

	Field: TileTypes
		Type: ProjectM.Terrain.BlockSetData/ReorderableArray_TileTypes
		Offset in Defining Type: 0x20
		Has Default: False

	Field: GridSize
		Type: ProjectM.Terrain.GridSize
		Offset in Defining Type: 0x28
		Has Default: False

	Field: BlockTypes
		Type: System.String[]
		Offset in Defining Type: 0x30
		Has Default: False

	Field: DefaultTileType
		Type: ProjectM.Terrain.BlocksetTileWithLevel
		Offset in Defining Type: 0x38
		Has Default: False

	Field: DefaultBlockType
		Type: System.String
		Offset in Defining Type: 0x48
		Has Default: False

	Field: PersistantPrefabLookup
		Type: System.Collections.Generic.List`1<UnityEngine.GameObject>
		Offset in Defining Type: 0x50
		Has Default: False

	Field: PersistentTilesByIndex
		Type: System.Collections.Generic.List`1<ProjectM.Terrain.PersistentTileType>
		Offset in Defining Type: 0x58
		Has Default: False

	Field: PersistentBaseTilesByIndex
		Type: System.Collections.Generic.List`1<ProjectM.Terrain.PersistentTileType>
		Offset in Defining Type: 0x60
		Has Default: False

	Method: get_BlockTypeCount:
		Accessibility: Public
		Return Type: System.UInt16
		File Offset 0x018045F0
		Ram Offset 0x1818051f0
		Virtual Method Slot: 65535

	Method: TryAssertOrFixValidness:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x007C5FE0
		Ram Offset 0x1807c6be0
		Virtual Method Slot: 65535

	Method: GetStillImportingAssets:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<System.String>
		File Offset 0x01804590
		Ram Offset 0x181805190
		Virtual Method Slot: 65535

	Method: UpgradeOutdatedTileTypes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x007345B0
		Ram Offset 0x1807351b0
		Virtual Method Slot: 65535
