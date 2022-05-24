Type: ProjectM.TeleportationRequestSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.TeleportationRequestSystem/TeleportTarget
		ProjectM.TeleportationRequestSystem/<>c__DisplayClass7_0
		ProjectM.TeleportationRequestSystem/ProjectM.<>c__DisplayClass_HandleTeleportationRequest

	Static Field: CheatDistanceRangeSquared
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 225

	Field: _DestroyBarrier
		Type: ProjectM.DestroyBarrier
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _SpawnBarrierSystem
		Type: ProjectM.SpawnBarrier
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _ChunkPortalManager
		Type: ProjectM.Terrain.ChunkObjectManager
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _TeleportRequestQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>HandleTeleportationRequest_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x48
		Has Default: False

	Field: <>HandleTeleportationRequest_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x58
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0229FFE0
		Ram Offset 0x1822a11e0
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x022A0110
		Ram Offset 0x1822a1310
		Virtual Method Slot: 13

	Method: GetTargetAndFollowers:
		Accessibility: Private
		Return Type: Unity.Collections.NativeList`1<ProjectM.TeleportationRequestSystem/TeleportTarget>
		File Offset 0x0229FA80
		Ram Offset 0x1822a0c80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: getFollowers
			Type: Unity.Entities.BufferFromEntity`1<ProjectM.FollowerBuffer>
			Default Value: 
		Parameter 2:
			Name: getTranslation
			Type: Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation>
			Default Value: 
		Parameter 3:
			Name: getDead
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Dead>
			Default Value: 
		Parameter 4:
			Name: allocator
			Type: Unity.Collections.Allocator
			Default Value: 
	Method: TeleportTargetsToPosition:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x022A0740
		Ram Offset 0x1822a1940
		Virtual Method Slot: 65535

		Parameter 0:
			Name: targets
			Type: Unity.Collections.NativeList`1<ProjectM.TeleportationRequestSystem/TeleportTarget>
			Default Value: 
		Parameter 1:
			Name: targetPosition
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 2:
			Name: targetCameraRotation
			Type: System.Nullable`1<System.Single>
			Default Value: 
		Parameter 3:
			Name: travelBuffPrefab
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 4:
			Name: getTravelBuff
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.TravelBuff>
			Default Value: 
		Parameter 5:
			Name: getTeleportBuff
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.TeleportBuff>
			Default Value: 
		Parameter 6:
			Name: getBuffComponentFuncs
			Type: ProjectM.BuffUtility/GetBuffComponentsFuncs
			Default Value: 
		Parameter 7:
			Name: spawnCommandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 8:
			Name: destroyCommandBuffer
			Type: EntityCommandBufferSafe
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
		File Offset 0x0229FDA0
		Ram Offset 0x1822a0fa0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForHandleTeleportationRequest_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x022A0B10
		Ram Offset 0x1822a1d10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_HandleTeleportationRequest_RunWithoutJobSystem_00000E66$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0229FD50
		Ram Offset 0x1822a0f50
		Virtual Method Slot: 65535
