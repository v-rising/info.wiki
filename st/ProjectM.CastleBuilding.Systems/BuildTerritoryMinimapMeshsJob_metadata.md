Type: ProjectM.CastleBuilding.BuildTerritoryMinimapMeshsJob:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Jobs.IJobParallelFor

	Field: MeshGroups
		Type: Unity.Collections.NativeList`1<ProjectM.CastleBuilding.MinimapMeshGroup>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: MeshGroupTileData
		Type: Unity.Collections.NativeList`1<ProjectM.CastleBuilding.TerritoryTile>
		Offset in Defining Type: 0x10
		Has Default: False

	Field: MeshGroupTranslationData
		Type: Unity.Collections.NativeList`1<Unity.Transforms.Translation>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: MeshGroupAllyCheckData
		Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: EdgeTiles
		Type: Unity.Collections.NativeList`1<ProjectM.CastleBuilding.TerritoryTile>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: EdgeCastleFloors
		Type: Unity.Collections.NativeList`1<ProjectM.CastleBuilding.CastleFloor>
		Offset in Defining Type: 0x50
		Has Default: False

	Field: EdgeFloorTranslation
		Type: Unity.Collections.NativeList`1<Unity.Transforms.Translation>
		Offset in Defining Type: 0x60
		Has Default: False

	Field: EdgeFloorEntity
		Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x70
		Has Default: False

	Field: GetCastleFloor
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor>
		Offset in Defining Type: 0x80
		Has Default: False

	Field: GetTerritoryTile
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.TerritoryTile>
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: GetTranslation
		Type: Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation>
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: GetIsBeingRemoved
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.RemovedCastleFloor>
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: CurrentMeshGroupIndex
		Type: System.Int32
		Offset in Defining Type: 0x100
		Has Default: False

	Method: Execute:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BDA0B0
		Ram Offset 0x184bdacb0
		Virtual Method Slot: 4

		Parameter 0:
			Name: i
			Type: System.Int32
			Default Value: 
	Method: AddSelfAndNeighbours:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BD99E0
		Ram Offset 0x184bda5e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: selfEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: meshGroup
			Type: ProjectM.CastleBuilding.MinimapMeshGroup
			Default Value: 
		Parameter 2:
			Name: territoryTile
			Type: ProjectM.CastleBuilding.TerritoryTile
			Default Value: 
		Parameter 3:
			Name: castleFloor
			Type: ProjectM.CastleBuilding.CastleFloor
			Default Value: 
		Parameter 4:
			Name: translation
			Type: Unity.Transforms.Translation
			Default Value: 
	Method: IsGrouped:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04BDA2D0
		Ram Offset 0x184bdaed0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: territoryTile
			Type: ProjectM.CastleBuilding.TerritoryTile
			Default Value: 