Type: ProjectM.WorldZoneCollection:
	Base Class: 
		System.ValueType

	Interfaces:
		System.IDisposable

	Field: WorldZoneEntities
		Type: Unity.Collections.NativeArray`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: WorldZoneIds
		Type: Unity.Collections.NativeArray`1<ProjectM.Terrain.WorldZoneId>
		Offset in Defining Type: 0x10
		Has Default: False

	Field: TerrainChunkMetadatas
		Type: Unity.Collections.NativeArray`1<ProjectM.Terrain.TerrainChunkMetadata>
		Offset in Defining Type: 0x20
		Has Default: False

	Method: Create:
		Accessibility: Public
		Return Type: ProjectM.WorldZoneCollection
		File Offset 0x0272A580
		Ram Offset 0x18272b780
		Virtual Method Slot: 65535

		Parameter 0:
			Name: queries
			Type: ProjectM.WorldZoneCollectionQueries
			Default Value: 
	Method: Create:
		Accessibility: Public
		Return Type: ProjectM.WorldZoneCollection
		File Offset 0x0272A650
		Ram Offset 0x18272b850
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0272A8A0
		Ram Offset 0x18272baa0
		Virtual Method Slot: 4

	Method: TryFindZoneForPosition:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0272A920
		Ram Offset 0x18272bb20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldPosition
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: zoneEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: zoneId
			Type: ProjectM.Terrain.WorldZoneId
			Default Value: 
	Method: TryFindZoneForWorldZoneId:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0272AB50
		Ram Offset 0x18272bd50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: zoneId
			Type: ProjectM.Terrain.WorldZoneId
			Default Value: 
		Parameter 1:
			Name: zoneEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryGetUserZoneData:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0272AC10
		Ram Offset 0x18272be10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: zoneId
			Type: ProjectM.Terrain.WorldZoneId
			Default Value: 
		Parameter 1:
			Name: userZoneDatas
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.UserMapZoneElement>
			Default Value: 
		Parameter 2:
			Name: userZoneData
			Type: ProjectM.UserMapZoneElement
			Default Value: 