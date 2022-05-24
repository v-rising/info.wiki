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
		File Offset 0x032D34F0
		Ram Offset 0x1832d46f0
		Virtual Method Slot: 65535

	Method: TryAssertOrFixValidness:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00C83970
		Ram Offset 0x180c84b70
		Virtual Method Slot: 65535

	Method: GetStillImportingAssets:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<System.String>
		File Offset 0x032D3490
		Ram Offset 0x1832d4690
		Virtual Method Slot: 65535

	Method: UpgradeOutdatedTileTypes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01365130
		Ram Offset 0x181366330
		Virtual Method Slot: 65535
