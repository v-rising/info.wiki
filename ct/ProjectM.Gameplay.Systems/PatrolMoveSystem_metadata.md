Type: ProjectM.PatrolMoveSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.PatrolMoveSystem/Initialized
		ProjectM.PatrolMoveSystem/SnapDisabledUnitsJob
		ProjectM.PatrolMoveSystem/<>c__DisplayClass12_0
		ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_UpdatePatrol
		ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_InstantiateGlobalPatrol
		ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_UpdateGlobalPatrol
		ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_MovePatrol
		ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_UpdateOffsets
		ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_SetFollowData

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _ModificationSystem
		Type: ProjectM.ModificationSystem
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _RoadPathGraphSystem
		Type: ProjectM.Pathfinding.WorldRoadGraphSystem
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _PlacementSystemData
		Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/SystemData
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _SnapDisabledUnitsChunkRange
		Type: ProjectM.ChunkRange
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: _SnapDisabledUnitsQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: <>UpdatePatrol_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: <>InstantiateGlobalPatrol_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: <>InstantiateGlobalPatrol_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: <>UpdateGlobalPatrol_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: <>UpdateGlobalPatrol_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x100
		Has Default: False

	Field: <>MovePatrol_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x108
		Has Default: False

	Field: <>UpdateOffsets_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x118
		Has Default: False

	Field: <>SetFollowData_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x128
		Has Default: False

	Field: <>SetFollowData_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x138
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02415E10
		Ram Offset 0x182417010
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x024161A0
		Ram Offset 0x1824173a0
		Virtual Method Slot: 9

	Method: GetNextWaypoint:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x02415800
		Ram Offset 0x182416a00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fromNode
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: currentNode
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: random
			Type: Unity.Mathematics.Random
			Default Value: 
		Parameter 3:
			Name: getNeighbours
			Type: Unity.Entities.BufferFromEntity`1<ProjectM.PathWaypointNeighbours>
			Default Value: 
		Parameter 4:
			Name: reachedDeadEnd
			Type: System.Boolean
			Default Value: 
	Method: _MoveTowards:
		Accessibility: Private
		Return Type: Unity.Mathematics.float3
		File Offset 0x02417D30
		Ram Offset 0x182418f30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: target
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 2:
			Name: minMovementspeed
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: maxMovementSpeed
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: deltaTime
			Type: System.Single
			Default Value: 
		Parameter 5:
			Name: maxDistance
			Type: System.Single
			Default Value: 
	Method: CreateNextPathRequest:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02415540
		Ram Offset 0x182416740
		Virtual Method Slot: 65535

		Parameter 0:
			Name: commandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 1:
			Name: patrolEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: busStops
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.PatrolBusStopNode>
			Default Value: 
		Parameter 3:
			Name: patrolState
			Type: ProjectM.GlobalPatrolState
			Default Value: 
		Parameter 4:
			Name: movePatrolState
			Type: ProjectM.MovePatrolState
			Default Value: 
		Parameter 5:
			Name: random
			Type: Unity.Mathematics.Random
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x024161B0
		Ram Offset 0x1824173b0
		Virtual Method Slot: 13

	Method: CheckPlacement:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02415350
		Ram Offset 0x182416550
		Virtual Method Slot: 65535

		Parameter 0:
			Name: unit
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: newPosition
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 2:
			Name: newRotation
			Type: Unity.Mathematics.quaternion
			Default Value: 
		Parameter 3:
			Name: getPlacementJobParams
			Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x02415B10
		Ram Offset 0x182416d10
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForUpdatePatrol_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02417A40
		Ram Offset 0x182418c40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForInstantiateGlobalPatrol_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02416E20
		Ram Offset 0x182418020
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForUpdateGlobalPatrol_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02417580
		Ram Offset 0x182418780
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForMovePatrol_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02417100
		Ram Offset 0x182418300
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForUpdateOffsets_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02417830
		Ram Offset 0x182418a30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForSetFollowData_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x024173B0
		Ram Offset 0x1824185b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_InstantiateGlobalPatrol_RunWithoutJobSystem_00000B09$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02415A20
		Ram Offset 0x182416c20
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_UpdateGlobalPatrol_RunWithoutJobSystem_00000B12$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02415AC0
		Ram Offset 0x182416cc0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_SetFollowData_RunWithoutJobSystem_00000B29$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02415A70
		Ram Offset 0x182416c70
		Virtual Method Slot: 65535
