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
		File Offset 0x010352F0
		Ram Offset 0x181035ef0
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
		File Offset 0x01035390
		Ram Offset 0x181035f90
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
		File Offset 0x010355B0
		Ram Offset 0x1810361b0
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
		File Offset 0x01035610
		Ram Offset 0x181036210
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
		File Offset 0x010348A0
		Ram Offset 0x1810354a0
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
		File Offset 0x010346C0
		Ram Offset 0x1810352c0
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
		File Offset 0x01034D00
		Ram Offset 0x181035900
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
		File Offset 0x01034F10
		Ram Offset 0x181035b10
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
		File Offset 0x01034BB0
		Ram Offset 0x1810357b0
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
		File Offset 0x010356B0
		Ram Offset 0x1810362b0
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
		File Offset 0x01035420
		Ram Offset 0x181036020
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
		File Offset 0x01035100
		Ram Offset 0x181035d00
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
		File Offset 0x01035380
		Ram Offset 0x181035f80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0244F570
		Ram Offset 0x182450170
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
		File Offset 0x00774080
		Ram Offset 0x180774c80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: T
			Default Value: 
	Method: Deserialize:
		Accessibility: Public
		Return Type: T
		File Offset 0x00774070
		Ram Offset 0x180774c70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ptr
			Type: System.Void*
			Default Value: 