Type: RoomRoofUpdateSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.RoomRoofUpdateSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.SpawnBarrier existingSystem = world.GetExistingSystem<ProjectM.SpawnBarrier>()
		this._SpawnBarrier = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.DestroyBarrier existingSystem2 = world2.GetExistingSystem<ProjectM.DestroyBarrier>()
		this._DestroyBarrier = existingSystem2

		Unity.Entities.World world3 = base.World

		ProjectM.GameDataSystem existingSystem3 = world3.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = existingSystem3

		Unity.Entities.World world4 = base.World

		ProjectM.PrefabCollectionSystem existingSystem4 = world4.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem4
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.RoomRoofUpdateSystem
	System.Void OnDestroy()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.RoomRoofUpdateSystem
	System.Void OnUpdate()
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)

		..ctor()

		System.Boolean isReadOnly = base.IsReadOnly

		Unity.Jobs.JobHandle dependency = .Dependency

		[instruction error - managed method being called is null]
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery

		Unity.Jobs.JobHandle jobHandle = Unity.Entities.JobChunkExtensions.ScheduleSingle<ProjectM.CastleBuilding.RoomRoofUpdateSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0>()

		base.set_Dependency()

		System.Boolean isReadOnly2 = base.IsReadOnly
		ulong local17 = 0

		Unity.Jobs.JobHandle dependency2 = .Dependency

		.ScheduleTimeInitialize(this, local17) //(RoomRoofUpdateSystem componentSystem, <>c__DisplayClass8_0& displayClass)

		Unity.Jobs.JobHandle jobHandle2 = Unity.Entities.JobChunkExtensions.ScheduleSingle<ProjectM.CastleBuilding.RoomRoofUpdateSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob1>()

		base.set_Dependency()

		EntityCommandBufferSafe entityCommandBufferSafe = SafeECBExtensions.CreateCommandBufferSafe()

		EntityCommandBufferSafe entityCommandBufferSafe2 = SafeECBExtensions.CreateCommandBufferSafe()
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleRoomConnection> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.CastleBuilding.CastleRoomConnection>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.WallRoofOrnament> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.CastleBuilding.WallRoofOrnament>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Roofs.RoofInstanceTypeId> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.Roofs.RoofInstanceTypeId>()

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity4 = .GetComponentDataFromEntity<Unity.Transforms.Translation>()

		Unity.Entities.ComponentDataFromEntity`1<Unity.Entities.DestroyTag> componentDataFromEntity5 = .GetComponentDataFromEntity<Unity.Entities.DestroyTag>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor> componentDataFromEntity6 = .GetComponentDataFromEntity<ProjectM.CastleBuilding.CastleFloor>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleRoof> componentDataFromEntity7 = .GetComponentDataFromEntity<ProjectM.CastleBuilding.CastleRoof>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TilePosition> componentDataFromEntity8 = .GetComponentDataFromEntity<ProjectM.TilePosition>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> componentDataFromEntity9 = .GetComponentDataFromEntity<ProjectM.PrefabGUID>()

		Unity.Entities.BufferFromEntity`1<ProjectM.Roofs.RoofTileVariations> bufferFromEntity = .GetBufferFromEntity<ProjectM.Roofs.RoofTileVariations>()
		  = bufferFromEntity.

		Unity.Entities.BufferFromEntity`1<ProjectM.Roofs.RoofRootBlobElement> bufferFromEntity2 = .GetBufferFromEntity<ProjectM.Roofs.RoofRootBlobElement>()
		  = bufferFromEntity2.

		Unity.Entities.BufferFromEntity`1<ProjectM.CastleBuilding.CastleRoomFloorsBuffer> bufferFromEntity3 = .GetBufferFromEntity<ProjectM.CastleBuilding.CastleRoomFloorsBuffer>()
		  = bufferFromEntity3.

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleRoom> componentDataFromEntity10 = .GetComponentDataFromEntity<ProjectM.CastleBuilding.CastleRoom>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloorRoof> componentDataFromEntity11 = .GetComponentDataFromEntity<ProjectM.CastleBuilding.CastleFloorRoof>()
		ulong local75 = 0
		ulong local76 = 0
		ulong local77 = 0
		System.Int32 constant91 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("FloodFill", {'constant91' (constant value of type System.UInt16)}, local75, local77) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		System.Int32 constant93 = 1
		ulong local80 = 0
		ulong local81 = 0

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("Generate", {'constant93' (constant value of type System.UInt16)}, local80, local81) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		ulong local83 = 0

		System.Int32 frameCount = UnityEngine.Time.frameCount

		ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get()

		ProjectM.SyncedServerDebugSettings syncedServerDebugSettings2 = ProjectM.SyncedServerDebugSettings.Get()
		System.Boolean allWaypointsUnlocked = syncedServerDebugSettings2.AllWaypointsUnlocked

		Unity.Jobs.JobHandle dependency3 = .Dependency
		System.Int32 4 = 4
		  = dependency3.
		this. = constant97
		  = dependency3.
		this. = allWaypointsUnlocked
		  = dependency3.
		this. = constant97
		  = dependency3.
		this. = allWaypointsUnlocked
		  = dependency3.
		this. = constant97
		  = dependency3.
		this. = allWaypointsUnlocked
		  = dependency3.
		this. = constant97
		this. = allWaypointsUnlocked

		if (_GameDataSystem == 0)
		      = dependency3.
		      = dependency3.
		    this. = constant98
		      = dependency3.
		    this.m_StatePtr = allWaypointsUnlocked
		      = dependency3.
		    this._DestroyBarrier = constant98
		      = dependency3.
		    this._PrefabCollectionSystem = allWaypointsUnlocked
		    this.<>OnUpdate_LambdaJob0_entityQuery = constant98
		    this.<>OnUpdate_LambdaJob1_entityQuery = 4

		    Unity.Jobs.JobHandle jobHandle3 = Unity.Jobs.IJobExtensions.Schedule<ProjectM.CastleBuilding.RoomRoofUpdateSystem/UpdateRoofsJob>()

		    base.set_Dependency()

		    Unity.Jobs.JobHandle dependency4 = .Dependency

		    Unity.Jobs.JobHandle jobHandle4 = .Dispose()

		    Unity.Jobs.JobHandle dependency5 = .Dependency

		    Unity.Jobs.JobHandle jobHandle5 = .Dispose()

		    [instruction error - managed method being called is null]

		    base.set_Dependency()
		    Unity.Entities.EntityCommandBufferSystem _SpawnBarrier = this._SpawnBarrier

		    Unity.Jobs.JobHandle dependency6 = .Dependency

		    _SpawnBarrier.AddJobHandleForProducer()
		    Unity.Entities.EntityCommandBufferSystem _DestroyBarrier = this._DestroyBarrier

		    Unity.Jobs.JobHandle dependency7 = .Dependency

		    _DestroyBarrier.AddJobHandleForProducer()
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.RoomRoofUpdateSystem
	System.Void .ctor()
		this.RequireWalls = True

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.RoomRoofUpdateSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.DestroyTag>()
		local5[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CastleBuilding.CastleRoom>()
		local5[1] = componentType2
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob0_entityQuery = constant27
		Unity.Entities.EntityQueryDesc[] local9 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local9[0] = entityQueryDesc2
		Unity.Entities.ComponentType[] local12 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CastleBuilding.CastleRoomEvent>()
		local12[0] = componentType3
		entityQueryDesc2.All = local12

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob1_entityQuery = constant48
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.RoomRoofUpdateSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.DestroyTag>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CastleBuilding.CastleRoom>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.RoomRoofUpdateSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob1_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.CastleBuilding.CastleRoomEvent>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()


