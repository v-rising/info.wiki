Type: ProjectM.Terrain.WorldInstanceZoneAuthoring:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Nested Types:
		ProjectM.Terrain.WorldInstanceZoneAuthoring/InstanceTexture

	Field: MinRegionSizeInTiles
		Type: System.Int32
		Offset in Defining Type: 0x18
		Has Default: False

	Field: ZoneInstanceType
		Type: ProjectM.Terrain.WorldZone
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: InstanceTextures
		Type: System.Collections.Generic.List`1<ProjectM.Terrain.WorldInstanceZoneAuthoring/InstanceTexture>
		Offset in Defining Type: 0x20
		Has Default: False

	Method: GetZoneCollection:
		Accessibility: Public
		Return Type: ProjectM.Terrain.WorldZoneCollectionAuthoring
		File Offset 0x011F3570
		Ram Offset 0x1811f4170
		Virtual Method Slot: 65535

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x011F2EB0
		Ram Offset 0x1811f3ab0
		Virtual Method Slot: 4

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
		File Offset 0x011F3640
		Ram Offset 0x1811f4240
		Virtual Method Slot: 65535
