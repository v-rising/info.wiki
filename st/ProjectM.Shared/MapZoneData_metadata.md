Type: ProjectM.Terrain.MapZoneData:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Nested Types:
		ProjectM.Terrain.MapZoneData/Discoverable

	Static Field: MaxVertices
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 255

	Static Field: MaxDiscoveries
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 255

	Field: ZoneType
		Type: ProjectM.Terrain.MapZoneType
		Offset in Defining Type: 0x0
		Has Default: False

	Field: ZoneIndex
		Type: System.Byte
		Offset in Defining Type: 0x1
		Has Default: False

	Field: Name
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x4
		Has Default: False

	Field: Description
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x14
		Has Default: False

	Field: LoreText
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x24
		Has Default: False

	Field: AutoRevealArea
		Type: System.Boolean
		Offset in Defining Type: 0x34
		Has Default: False

	Field: Color
		Type: UnityEngine.Color
		Offset in Defining Type: 0x38
		Has Default: False

	Field: ChunkCoordinate
		Type: ProjectM.Terrain.TerrainChunk
		Offset in Defining Type: 0x48
		Has Default: False

	Field: ServantMissionAsset
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x50
		Has Default: False

	Method: get_ZoneId:
		Accessibility: Public
		Return Type: ProjectM.Terrain.MapZoneId
		File Offset 0x00DB9380
		Ram Offset 0x180db9f80
		Virtual Method Slot: 65535
