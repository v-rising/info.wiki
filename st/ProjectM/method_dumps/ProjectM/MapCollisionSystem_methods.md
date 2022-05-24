Type: MapCollisionSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.MapCollisionSystem
	System.Void OnCreate()

		ProjectM.Tiles.TileMapCollisionMath/TilePolygons tilePolygons = ProjectM.Tiles.TileCollisionHelper.CreateLinePolygon()
		this._TilePolygons = constant5
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> triangleTopLeft = tilePolygons.TriangleTopLeft
		this._TilePolygons.TriangleTopLeft = triangleTopLeft
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> triangleTopRight = tilePolygons.TriangleTopRight
		this._TilePolygons.TriangleTopRight = triangleTopRight
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> triangleBottomLeft = tilePolygons.TriangleBottomLeft
		this._TilePolygons.TriangleBottomLeft = triangleBottomLeft
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> triangleBottomRight = tilePolygons.TriangleBottomRight
		this._TilePolygons.TriangleBottomRight = triangleBottomRight

		Unity.Entities.World world = base.World

		ProjectM.Terrain.TerrainManager orCreateSystem = world.GetOrCreateSystem<ProjectM.Terrain.TerrainManager>()
		this._TerrainManager = orCreateSystem

		Unity.Entities.World world2 = base.World

		System.Boolean isClientWorld = ProjectM.WorldUtility.IsClientWorld(world2) //(World world)
		this._IsClient = isClientWorld
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.MapCollisionSystem
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MapCollisionSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		System.Int64 local2 = 344
		ulong local3 = 0
		System.Int64 local4 = 344
		ulong local5 = 0
		ulong local6 = 0
		System.Int64 local7 = 280
		ProjectM.Terrain.TerrainManager local8 = this._TerrainManager
		ulong local9 = 0

		ProjectM.Terrain.TerrainChunkLookup local10 = .GetChunksAndComplete()
		System.Int64 local11 = 1

		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkTileCollision> local12 = .GetBufferFromEntity<ProjectM.Terrain.ChunkTileCollision>()
		  = local12.
		System.Int64 local13 = 1

		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkGameplayHeights> local14 = .GetBufferFromEntity<ProjectM.Terrain.ChunkGameplayHeights>()
		  = local14.
		System.Int64 local15 = 1

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> local16 = .GetComponentDataFromEntity<ProjectM.PrefabGUID>()
		Unity.Entities.LookupCache local18 = local16.m_Cache
		System.Int64 local19 = 1

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.NetworkInterpolated_Client> local20 = .GetComponentDataFromEntity<ProjectM.Network.NetworkInterpolated_Client>()
		Unity.Entities.LookupCache local22 = local20.m_Cache
		System.Int64 local23 = 1

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.IsSpellControlled> local24 = .GetComponentDataFromEntity<ProjectM.IsSpellControlled>()
		Unity.Entities.LookupCache local26 = local24.m_Cache
		ProjectM.Tiles.TileMapCollisionMath/TilePolygons local30 = this._TilePolygons
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> local31 = this._TilePolygons.TriangleTopLeft
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> local32 = this._TilePolygons.TriangleTopRight
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> local33 = this._TilePolygons.TriangleBottomLeft
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> local34 = this._TilePolygons.TriangleBottomRight

		ProjectM.Tiles.TileMapCollisionMath/MapData local36 = ProjectM.Tiles.TileCollisionHelper.CreateMapData()
		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkTileCollision> local37 = local36._GetTileCollision
		  = local36.



	Generated Pseudocode:

	Declaring Type: ProjectM.MapCollisionSystem
	static System.Void ExecuteJob(Unity.Entities.Entity entity, ProjectM.LastTranslation& lastPosition, Unity.Transforms.Translation& position, ProjectM.MapCollision& mapCollision, ProjectM.Tiles.TileMapCollisionMath/MapData& mapData, System.Boolean useTriangles, Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> getPrefabGUID, System.Boolean isClient, Unity.Entities.ComponentDataFromEntity`1<ProjectM.IsSpellControlled> getIsSpellControlled, Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.NetworkInterpolated_Client> getNetworkInterpolated_Client)
		ulong local10 = 0
		ulong local11 = 0

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean != False)

		    System.Boolean boolean2 = .HasComponent(entity) //(Entity entity)

		    if (boolean2 == False)
		        System.Int32 1 = 1
		    else

		        ProjectM.IsSpellControlled item = .Item
		        ProjectM.ModifiableBool local16 = item.Value

		        System.Boolean boolean3 = ProjectM.ModifiableBool.op_Implicit(local16) //(ModifiableBool e)
		        System.Boolean local18 = boolean3 == False
		    else
		    endif
            

		    if (mapCollision.CollidesAgainstMapFlags != local11)
                goto INSN_184C26E97
            endif

		    INSN_184C26E97:
		    ProjectM.ModifiableBool isActive = mapCollision.IsActive

		    System.Boolean boolean4 = ProjectM.ModifiableBool.op_Implicit(isActive) //(ModifiableBool e)
		    System.Boolean local22 = boolean4 != False

		    if (local11 != 0)
                goto INSN_184C271EF
            endif

		    if (local22 == False)
                goto INSN_184C271EF
            endif
		    ProjectM.ModifiableBool flyOnly = mapCollision.FlyOnly
		    ProjectM.Tiles.MapCollisionFlags collidesAgainstMapFlags = mapCollision.CollidesAgainstMapFlags

		    System.Boolean boolean5 = ProjectM.ModifiableBool.op_Implicit(flyOnly) //(ModifiableBool e)
		    System.Byte local27 = collidesAgainstMapFlags.value__
		      = lastPosition.
		      = collidesAgainstMapFlags.
		      = position.
		      = collidesAgainstMapFlags.
		      = collidesAgainstMapFlags.
		      = collidesAgainstMapFlags.
		      = collidesAgainstMapFlags.
		      = collidesAgainstMapFlags.
		      = collidesAgainstMapFlags.
		      = collidesAgainstMapFlags.
		      = collidesAgainstMapFlags.
		      = collidesAgainstMapFlags.

		    ProjectM.Tiles.TileMapCollisionMath/CollisionData collisionData = ProjectM.Tiles.TileMapCollisionMath.CheckMovingCircle()

		    if (collisionData != 0)
                goto INSN_184C27077
            endif
		    position. = boolean5
		    System.Int32 tileIndex = collisionData.TileIndex

		    ProjectM.DebugHelper.LogIfNaN()

		    INSN_184C27077:
		      = collidesAgainstMapFlags.
		    collisionData.CollisionPoint = constant30
		      = collidesAgainstMapFlags.
		    collisionData.TileIndex = tileIndex
		      = collidesAgainstMapFlags.
		    collisionData. = constant30
		      = collidesAgainstMapFlags.
		    collisionData. = tileIndex
		      = collidesAgainstMapFlags.
		    collisionData. = constant30
		      = collidesAgainstMapFlags.
		    collisionData. = tileIndex
		      = collidesAgainstMapFlags.
		    collisionData. = constant30
		      = collidesAgainstMapFlags.
		    collisionData. = tileIndex
		      = collidesAgainstMapFlags.
		    collisionData. = constant30
		      = collidesAgainstMapFlags.
		    collisionData. = tileIndex
		    collisionData. = constant30

		    Unity.Mathematics.float2 float2 = ProjectM.Tiles.TileCollisionHelper.SolveSlideCollision()
		      = float2.
		    position. = local35

		    ProjectM.DebugHelper.LogIfNaN()
		    mapCollision.Result.CollisionNormal.y = local36

		    INSN_184C271EF:
		      = position.
		    lastPosition. = local36
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.MapCollisionSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MapCollisionSystem
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.MapCollisionSystem.<>GetEntityQuery_ForMapCollisionJob_NonUnits_From()
		this.<>MapCollisionJob_NonUnits_entityQuery = constant11
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local6 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local6, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.MapCollisionSystem/ProjectM.<>c__DisplayClass_MapCollisionJob_NonUnits.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.MapCollisionSystem/ProjectM.<>c__DisplayClass_MapCollisionJob_NonUnits.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.MapCollisionSystem/ProjectM.<>c__DisplayClass_MapCollisionJob_NonUnits.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local10 = 0
		ulong local11 = 0
		System.Int32 constant21 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("MapCollisionJob_NonUnits", {'constant21' (constant value of type System.UInt16)}, local10, local11) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>MapCollisionJob_NonUnits_profilerMarker = intPtr

		Unity.Entities.EntityQuery entityQuery2 = ProjectM.MapCollisionSystem.<>GetEntityQuery_ForMapCollisionJob_Units_From()
		this.<>MapCollisionJob_Units_entityQuery = constant23
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local17 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local17, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.MapCollisionSystem/ProjectM.<>c__DisplayClass_MapCollisionJob_Units.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.MapCollisionSystem/ProjectM.<>c__DisplayClass_MapCollisionJob_Units.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.MapCollisionSystem/ProjectM.<>c__DisplayClass_MapCollisionJob_Units.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		ulong local21 = 0
		ulong local22 = 0
		System.Int32 constant33 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("MapCollisionJob_Units", {'constant33' (constant value of type System.UInt16)}, local21, local22) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>MapCollisionJob_Units_profilerMarker = intPtr2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MapCollisionSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForMapCollisionJob_NonUnits_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.PlayerCharacter>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.LastTranslation>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<Unity.Transforms.Translation>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.MapCollision>()
		local4[3] = componentType4
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant34
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.MapCollisionSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForMapCollisionJob_Units_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.LastTranslation>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<Unity.Transforms.Translation>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.MapCollision>()
		local4[2] = componentType3
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local8 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.PlayerCharacter>()
		local8[0] = componentType4
		entityQueryDesc.None = local8

		[instruction error - managed method being called is null]
		componentSystem. = constant38
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.MapCollisionSystem
	static System.Void Initialize$<>c__DisplayClass_MapCollisionJob_NonUnits_RunWithoutJobSystem_00000E88$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MapCollisionSystem
	static System.Void Initialize$<>c__DisplayClass_MapCollisionJob_Units_RunWithoutJobSystem_00000E91$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


