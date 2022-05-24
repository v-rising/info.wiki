Type: ProjectM.Pathfinding.PathRequest:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: Start
		Type: Unity.Mathematics.float2
		Offset in Defining Type: 0x0
		Has Default: False

	Field: AgentMapCollisionRadius
		Type: System.Single
		Offset in Defining Type: 0x8
		Has Default: False

	Field: SearchBounds
		Type: ProjectM.BoundsMinMax
		Offset in Defining Type: 0xC
		Has Default: False

	Field: AgentTerrainPreferences
		Type: ProjectM.Pathfinding.TerrainData
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: MaxExpansions
		Type: System.Int32
		Offset in Defining Type: 0x24
		Has Default: False

	Field: UseSmoothing
		Type: System.Boolean
		Offset in Defining Type: 0x28
		Has Default: False

	Field: Solver
		Type: ProjectM.Pathfinding.PathfindingSolver
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: Status
		Type: ProjectM.Pathfinding.PathRequestStatus
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: AgentEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x40
		Has Default: False

	Field: HandledFrame
		Type: System.Int32
		Offset in Defining Type: 0x48
		Has Default: False

	Field: Destroy
		Type: System.Boolean
		Offset in Defining Type: 0x4C
		Has Default: False

	Method: Create:
		Accessibility: Public
		Return Type: ProjectM.Pathfinding.PathRequest
		File Offset 0x03BB63A0
		Ram Offset 0x183bb6fa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: start
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 1:
			Name: agentMapCollisionRadius
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: agentTerrainPreferences
			Type: ProjectM.Pathfinding.TerrainData
			Default Value: 
		Parameter 3:
			Name: maxExpansions
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: useSmoothing
			Type: System.Boolean
			Default Value: 
		Parameter 5:
			Name: solver
			Type: ProjectM.Pathfinding.PathfindingSolver
			Default Value: 
		Parameter 6:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: Create:
		Accessibility: Public
		Return Type: ProjectM.Pathfinding.PathRequest
		File Offset 0x03BB61F0
		Ram Offset 0x183bb6df0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: start
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 1:
			Name: end
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 2:
			Name: agentMapCollisionRadius
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: maxExpansions
			Type: System.Int32
			Default Value: 