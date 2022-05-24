Type: ProjectM.CastleBuilding.UpdateTerritoryRelationsJob:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Jobs.IJobParallelFor

	Field: GetCastleFloor
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: GetTerritoryTile
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.TerritoryTile>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: TeamChecker
		Type: ProjectM.TeamChecker
		Offset in Defining Type: 0x40
		Has Default: False

	Field: SampleEntities
		Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x140
		Has Default: False

	Field: NewRelationsMinimapIndex
		Type: Unity.Collections.NativeList`1<System.Int32>
		Offset in Defining Type: 0x150
		Has Default: False

	Field: NewRelationsMinimapValue
		Type: Unity.Collections.NativeList`1<System.Boolean>
		Offset in Defining Type: 0x160
		Has Default: False

	Field: UpdatedEntities
		Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x170
		Has Default: False

	Field: CommandBuffer
		Type: Unity.Entities.EntityCommandBuffer
		Offset in Defining Type: 0x180
		Has Default: False

	Field: LocalPlayerEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x190
		Has Default: False

	Method: Execute:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0496EA60
		Ram Offset 0x18496f660
		Virtual Method Slot: 4

		Parameter 0:
			Name: i
			Type: System.Int32
			Default Value: 
	Method: UpdateAllegiance:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0496EBB0
		Ram Offset 0x18496f7b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: allyValue
			Type: System.Single
			Default Value: 
	Method: IsUpdated:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0496EB50
		Ram Offset 0x18496f750
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 