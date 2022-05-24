Type: ProjectM.Terrain.BlockSetTileTypes:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IBufferElementData

	Field: ID
		Type: System.UInt16
		Offset in Defining Type: 0x0
		Has Default: False

	Field: SlotState
		Type: ProjectM.Terrain.PersistentSlotState
		Offset in Defining Type: 0x4
		Has Default: False

	Field: BlockGroup
		Type: ProjectM.Terrain.BlockGroup
		Offset in Defining Type: 0x8
		Has Default: False

	Field: TileTypeGuid
		Type: ProjectM.AssetGuid
		Offset in Defining Type: 0xC
		Has Default: False

	Field: TileTypeName
		Type: Unity.Collections.FixedString64
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: HideBrush
		Type: System.Boolean
		Offset in Defining Type: 0x5C
		Has Default: False

	Field: Level
		Type: System.Int32
		Offset in Defining Type: 0x60
		Has Default: False

	Field: Color
		Type: UnityEngine.Color
		Offset in Defining Type: 0x64
		Has Default: False
