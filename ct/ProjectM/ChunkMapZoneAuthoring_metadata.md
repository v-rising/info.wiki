Type: ProjectM.Terrain.ChunkMapZoneAuthoring:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:

	Field: ZoneType
		Type: ProjectM.Terrain.MapZoneType
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Name
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: Description
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: LoreText
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: AutoRevealArea
		Type: System.Boolean
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: ColorAsset
		Type: ProjectM.ColorAsset
		Offset in Defining Type: 0x50
		Has Default: False

	Field: DiscoverableAsset
		Type: ProjectM.Terrain.ChunkMapZoneDiscoverables
		Offset in Defining Type: 0x58
		Has Default: False

	Field: ServantMissionAsset
		Type: ProjectM.MissionDataAsset
		Offset in Defining Type: 0x60
		Has Default: False

	Method: GetZoneColor:
		Accessibility: Public
		Return Type: UnityEngine.Color
		File Offset 0x023E4090
		Ram Offset 0x1823e5290
		Virtual Method Slot: 65535

	Method: GetVertices:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.Terrain.ChunkMapZoneVertexAuthoring>
		File Offset 0x023E3DC0
		Ram Offset 0x1823e4fc0
		Virtual Method Slot: 65535

	Method: GetNativePolygon:
		Accessibility: Public
		Return Type: Unity.Collections.NativeList`1<Unity.Mathematics.float2>
		File Offset 0x023E3A40
		Ram Offset 0x1823e4c40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: allocator
			Type: Unity.Collections.Allocator
			Default Value: 
	Method: GetEdgeColor:
		Accessibility: Public
		Return Type: UnityEngine.Color
		File Offset 0x023E3910
		Ram Offset 0x1823e4b10
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A5DD20
		Ram Offset 0x181a5ef20
		Virtual Method Slot: 65535
