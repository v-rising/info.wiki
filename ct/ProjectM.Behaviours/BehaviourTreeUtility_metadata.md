Type: ProjectM.Behaviours.BehaviourTreeUtility:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		ProjectM.Behaviours.BehaviourTreeUtility/Abilities
		ProjectM.Behaviours.BehaviourTreeUtility/FindPathToPositionTickResult

	Method: LineOfSight:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02832580
		Ram Offset 0x182833780
		Virtual Method Slot: 65535

		Parameter 0:
			Name: start
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: end
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 2:
			Name: jobData
			Type: ProjectM.Behaviours.BehaviourTreeJobData
			Default Value: 
	Method: PathfindingLineOfSight:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02832620
		Ram Offset 0x182833820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: start
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: end
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 2:
			Name: mapCollisionRadius
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: agentTerrainData
			Type: ProjectM.Pathfinding.TerrainData
			Default Value: 
		Parameter 4:
			Name: miscAiGameplayData
			Type: ProjectM.MiscAiGameplayData
			Default Value: 
		Parameter 5:
			Name: jobData
			Type: ProjectM.Behaviours.BehaviourTreeJobData
			Default Value: 
	Method: TryFindFirstWalkable:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02832840
		Ram Offset 0x182833a40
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
			Name: mapCollisionRadius
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: agentTerrainData
			Type: ProjectM.Pathfinding.TerrainData
			Default Value: 
		Parameter 4:
			Name: jobData
			Type: ProjectM.Behaviours.BehaviourTreeJobData
			Default Value: 
		Parameter 5:
			Name: result
			Type: Unity.Mathematics.float2
			Default Value: 
	Method: TryGetIndexOf:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x028328A0
		Ram Offset 0x182833aa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: node
			Type: ProjectM.Behaviours.BehaviourTreeNode
			Default Value: 
		Parameter 1:
			Name: childNodeIndex
			Type: System.UInt16
			Default Value: 
		Parameter 2:
			Name: result
			Type: System.Int32
			Default Value: 
	Method: CreatePathRequest:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x02831B30
		Ram Offset 0x182832d30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: owner
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: solver
			Type: ProjectM.Pathfinding.PathfindingSolver
			Default Value: 
		Parameter 2:
			Name: context
			Type: ProjectM.Behaviours.BehaviourTreeExpansionContext
			Default Value: 
		Parameter 3:
			Name: jobData
			Type: ProjectM.Behaviours.BehaviourTreeJobData
			Default Value: 
		Parameter 4:
			Name: maxExpansionsOverride
			Type: System.Int32
			Default Value: -1
	Method: CreatePathRequestEntity:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x02831950
		Ram Offset 0x182832b50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: commandBuffer
			Type: EntityCommandBufferSafe/ParallelWriter
			Default Value: 
		Parameter 1:
			Name: jobIndex
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: pathRequest
			Type: ProjectM.Pathfinding.PathRequest
			Default Value: 
	Method: FindPathToPosition_Initialize:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeResult
		File Offset 0x02831F90
		Ram Offset 0x182833190
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pos
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 1:
			Name: requestEntityBlackboardIndex
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: context
			Type: ProjectM.Behaviours.BehaviourTreeExpansionContext
			Default Value: 
		Parameter 3:
			Name: jobData
			Type: ProjectM.Behaviours.BehaviourTreeJobData
			Default Value: 
		Parameter 4:
			Name: maxExpansionsOverride
			Type: System.Int32
			Default Value: -1
	Method: FindPathToPosition_Tick:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeUtility/FindPathToPositionTickResult
		File Offset 0x028321A0
		Ram Offset 0x1828333a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pathRequestRegisterIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: context
			Type: ProjectM.Behaviours.BehaviourTreeExpansionContext
			Default Value: 
		Parameter 2:
			Name: jobData
			Type: ProjectM.Behaviours.BehaviourTreeJobData
			Default Value: 
	Method: FindPathToPosition_Abort:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02831E40
		Ram Offset 0x182833040
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pathRequestRegisterIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: context
			Type: ProjectM.Behaviours.BehaviourTreeExpansionContext
			Default Value: 
		Parameter 2:
			Name: jobData
			Type: ProjectM.Behaviours.BehaviourTreeJobData
			Default Value: 
	Method: TryGetRandomTileInArea:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02832940
		Ram Offset 0x182833b40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pos
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 1:
			Name: radius
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 2:
			Name: context
			Type: ProjectM.Behaviours.BehaviourTreeExpansionContext
			Default Value: 
		Parameter 3:
			Name: jobData
			Type: ProjectM.Behaviours.BehaviourTreeJobData
			Default Value: 
		Parameter 4:
			Name: result
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 5:
			Name: maxTries
			Type: System.Int32
			Default Value: 10
	Method: SetMoveSpeed:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028326B0
		Ram Offset 0x1828338b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: jobData
			Type: ProjectM.Behaviours.BehaviourTreeJobData
			Default Value: 
		Parameter 1:
			Name: context
			Type: ProjectM.Behaviours.BehaviourTreeExpansionContext
			Default Value: 
		Parameter 2:
			Name: moveSpeed
			Type: System.Single
			Default Value: 
	Method: IsBlocked:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x02832390
		Ram Offset 0x182833590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: context
			Type: ProjectM.Behaviours.BehaviourTreeExpansionContext
			Default Value: 
		Parameter 1:
			Name: jobData
			Type: ProjectM.Behaviours.BehaviourTreeJobData
			Default Value: 
		Parameter 2:
			Name: subjectPosition
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 3:
			Name: direction
			Type: Unity.Mathematics.float2
			Default Value: 
	Method: ParseBool:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeResult
		File Offset 0x02832610
		Ram Offset 0x182833810
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C6FE00
		Ram Offset 0x181c71000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: T
			Default Value: 
		Parameter 1:
			Name: ptr
			Type: System.Void*
			Default Value: 
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x01C6FE20
		Ram Offset 0x181c71020
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: T
			Default Value: 
	Method: Deserialize:
		Accessibility: Public
		Return Type: T
		File Offset 0x015AE3B0
		Ram Offset 0x1815af5b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ptr
			Type: System.Void*
			Default Value: 