Type: ProjectM.Pathfinding.PathfindingTerrainDataBuffersReadOnly:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: One
		Type: Unity.Entities.BufferFromEntity`1<ProjectM.Pathfinding.PathfindingTerrainDataElement1>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Two
		Type: Unity.Entities.BufferFromEntity`1<ProjectM.Pathfinding.PathfindingTerrainDataElement2>
		Offset in Defining Type: 0x28
		Has Default: False

	Method: FromSystem:
		Accessibility: Public
		Return Type: ProjectM.Pathfinding.PathfindingTerrainDataBuffersReadOnly
		File Offset 0x01D36F50
		Ram Offset 0x181d37b50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: Unity.Entities.SystemBase
			Default Value: 
	Method: GetBufferFromEntity:
		Accessibility: Public
		Return Type: Unity.Collections.NativeArray`1<ProjectM.Pathfinding.TerrainData>
		File Offset 0x01D37060
		Ram Offset 0x181d37c60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: agentSize
			Type: ProjectM.Pathfinding.PathfindingAgentSize
			Default Value: 