Type: ProjectM.Terrain.WorldZoneAuthoring:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: Zone
		Type: ProjectM.Terrain.WorldZone
		Offset in Defining Type: 0x18
		Has Default: False

	Field: StartChunk
		Type: Unity.Mathematics.int2
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: ChunkSize
		Type: Unity.Mathematics.int2
		Offset in Defining Type: 0x24
		Has Default: False

	Field: MapDefinition
		Type: ProjectM.Terrain.MapMaker.MapMakerDefinition
		Offset in Defining Type: 0x30
		Has Default: False

	Method: GetZoneCollection:
		Accessibility: Public
		Return Type: ProjectM.Terrain.WorldZoneCollectionAuthoring
		File Offset 0x011F8BE0
		Ram Offset 0x1811f97e0
		Virtual Method Slot: 65535

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x011F8800
		Ram Offset 0x1811f9400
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
		File Offset 0x011F8CB0
		Ram Offset 0x1811f98b0
		Virtual Method Slot: 65535
