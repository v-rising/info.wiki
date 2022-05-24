Type: GlobalCritterSpawnManager


	Generated Pseudocode:

	Declaring Type: ProjectM.GlobalCritterSpawnManager
	System.Void OnCreate()

		ProjectM.Tiles.TileMapCollisionMath/TilePolygons tilePolygons = ProjectM.Tiles.TileCollisionHelper.CreateLinePolygon()
		this.TilePolygons = constant10
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> triangleTopLeft = tilePolygons.TriangleTopLeft
		this.TilePolygons.TriangleTopLeft = triangleTopLeft
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> triangleTopRight = tilePolygons.TriangleTopRight
		this.TilePolygons.TriangleTopRight = triangleTopRight
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> triangleBottomLeft = tilePolygons.TriangleBottomLeft
		this.TilePolygons.TriangleBottomLeft = triangleBottomLeft
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> triangleBottomRight = tilePolygons.TriangleBottomRight
		this.TilePolygons.TriangleBottomRight = triangleBottomRight

		Unity.Entities.World world = base.World

		ProjectM.Terrain.TerrainManager orCreateSystem = world.GetOrCreateSystem<ProjectM.Terrain.TerrainManager>()
		this.TerrainManager = orCreateSystem

		Unity.Entities.World world2 = base.World

		ProjectM.PrefabCollectionSystem orCreateSystem2 = world2.GetOrCreateSystem<ProjectM.PrefabCollectionSystem>()
		this.PrefabCollectionSystem = orCreateSystem2
		Unity.Entities.ComponentType[] local13 = new Unity.Entities.ComponentType[2]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'LocalUser' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local13[0] = componentType

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'Controller' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		local13[1] = componentType2

		[instruction error - managed method being called is null]
		System.Int32 1 = 1
		this.LocalPlayerQuery = constant32

		System.Int32 int32 = UnityEngine.Random.Range(1, 0x989680) //(Int32 minInclusive, Int32 maxExclusive)
		System.Single playerVisionFrustumAngle = this.PlayerVisionFrustumAngle
		System.Single local26 = playerVisionFrustumAngle * 3.1415927
		this.MinDistanceSq = 625
		System.Single local27 = local26 / 180
		this.MaxDistanceSq = 1600
		this.AngleIncrement = 1.2566371
		this.Randomizer = int32
		this.PlayerVisionFrustumAngle = local27
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.GlobalCritterSpawnManager
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GlobalCritterSpawnManager
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		ulong local3 = 0
		System.Int32 88 = 88
		ulong local4 = 0

		Unity.Core.TimeData local5 = base.Time
		System.Single local6 = this.TimeSinceLastSpawn
		this.TimeSinceLastSpawn = local6
		ulong local7 = 0
		this.TimeSinceLastSpawn = local2
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)
		ulong local8 = 0

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription local9 = base.Entities
		ulong local10 = 0
		ulong local11 = 0

		.ScheduleTimeInitialize(this, local7) //(GlobalCritterSpawnManager componentSystem, <>c__DisplayClass18_0& displayClass)
		ulong local12 = 0

		base.CompleteDependency()
		Unity.Entities.EntityQuery local13 = this.<>OnUpdate_LambdaJob0_entityQuery
		ulong local14 = 0

		System.Boolean local15 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (local15 != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate local16 = ProjectM.GlobalCritterSpawnManager/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		ulong local17 = 0
		Unity.Profiling.ProfilerMarker local18 = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.GlobalCritterSpawnManager/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(local10, local13, local16) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		System.Int64 local20 = 1
		ulong local21 = 0
		ulong local22 = 0

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local10) //(IntPtr markerPtr)

		if (constant39 != 0)
            goto INSN_18486D28F
        endif

		if (local20 == 0)
            goto INSN_18486C4C3
        endif
		System.UInt32 local23 = local20 - 1

		INSN_18486C4C3:
		ulong local24 = 0

		[instruction error - managed method being called is null]

		System.Int32 local25 = .Length

		.Dispose()

		if (local25 >= 5)
            goto INSN_18486D0C0
        endif
		ulong local26 = 0

		Unity.Entities.Entity local27 = .GetLocalUser()
		ulong local28 = 0

		[instruction error - managed method being called is null]
		ulong local29 = 0

		[instruction error - managed method being called is null]

		if (local27 != 0)
            goto INSN_18486D0C0
        endif
		ulong local30 = 0

		Unity.Entities.EntityManager local31 = .EntityManager

		ProjectM.EntityInput local32 = .GetComponentData<ProjectM.EntityInput>()
		System.Single local33 = local32.AimPosition.z
		Unity.Mathematics.float3 local34 = local32.AimDirection
		Unity.Mathematics.float3 local35 = local32.AimPositionPlane
		System.Int32 local36 = local32.HoveredEntity.Version
		ProjectM.InputState local37 = local32.State
		ProjectM.InputFlag local38 = local32.State.InputsDown
		ProjectM.InputFlag local39 = local32.State.InputsUpInThisContext
		ulong local41 = 0

		if (local40 > local41)
            goto INSN_18486C6CE
        endif
		System.Single local42 = local32.AimPosition.z
		Unity.Mathematics.float3 local43 = local32.AimDirection
		Unity.Mathematics.float3 local44 = local32.AimPositionPlane
		System.Int32 local45 = local32.HoveredEntity.Version
		ProjectM.InputState local46 = local32.State
		ProjectM.InputFlag local47 = local32.State.InputsDown
		ProjectM.InputFlag local48 = local32.State.InputsUpInThisContext
		System.Single local49 = local32.AimPosition.z
		Unity.Mathematics.float3 local50 = local32.AimDirection
		Unity.Mathematics.float3 local51 = local32.AimPositionPlane
		System.Int32 local52 = local32.HoveredEntity.Version
		ProjectM.InputState local53 = local32.State

		if (local54 <= local41)
            goto INSN_18486D0C0
        endif

		INSN_18486C6CE:
		System.Single local55 = local32.AimPosition.z
		Unity.Mathematics.float3 local56 = local32.AimDirection
		Unity.Mathematics.float3 local57 = local32.AimPositionPlane
		System.Int32 local58 = local32.HoveredEntity.Version
		ProjectM.InputState local59 = local32.State
		ProjectM.InputFlag local60 = local32.State.InputsDown
		ProjectM.InputFlag local61 = local32.State.InputsUpInThisContext
		System.Single local62 = local32.AimPosition.z
		Unity.Mathematics.float3 local63 = local32.AimDirection
		Unity.Mathematics.float3 local64 = local32.AimPositionPlane
		System.Int32 local65 = local32.HoveredEntity.Version
		ProjectM.InputState local66 = local32.State
		ProjectM.InputFlag local67 = local32.State.InputsDown
		ProjectM.InputFlag local68 = local32.State.InputsUpInThisContext
		System.Single local69 = local32.AimPosition.z
		Unity.Mathematics.float3 local70 = local32.AimDirection
		Unity.Mathematics.float3 local71 = local32.AimPositionPlane
		System.Int32 local72 = local32.HoveredEntity.Version
		ProjectM.InputState local73 = local32.State
		ulong local75 = 0
		ulong local76 = 0

		Unity.Mathematics.float3 local77 = Unity.Mathematics.math.normalizesafe()
		System.Single local78 = local77.z
		ulong local79 = 0

		Unity.Entities.EntityManager local80 = .EntityManager

		Unity.Transforms.Translation local81 = .GetComponentData<Unity.Transforms.Translation>()
		  = local81.
		ulong local82 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)
		ulong local83 = 0

		[instruction error - managed method being called is null]
		ulong local84 = 0
		System.Int32 88 = 88
		ulong local85 = 0

		.ScheduleTimeInitialize()
		ulong local86 = 0

		.CompleteDependency()
		ulong local87 = 0

		System.Boolean local88 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (local88 == False)
            goto INSN_18486C972
        endif
		 += 8

		INSN_18486C972:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate local89 = ProjectM.GlobalCritterSpawnManager/ProjectM.<>c__DisplayClass_FindValidCritterSpawns.s_RunWithoutJobSystemDelegateFieldNoBurst
		ulong local90 = 0

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.GlobalCritterSpawnManager/ProjectM.<>c__DisplayClass_FindValidCritterSpawns>()
		ulong local92 = 0
		ulong local93 = 0

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (local54 != 0)
            goto INSN_18486D29A
        endif
		ulong local94 = 0

		.WriteToDisplayClass(local7) //(<>c__DisplayClass18_0& displayClass)

		System.Int32 local95 = .Length
		ulong local96 = 0

		System.Int32 local97 = .get_Length()

		System.Int32 local98 = .Length
		System.UInt32 local99 = local23 * local98

		Unity.Entities.Entity local100 = .Item
		ulong local101 = 0

		Unity.Entities.EntityManager local102 = .EntityManager

		ProjectM.CritterSpawn local103 = Unity.Entities.EntityManagerManagedComponentExtensions.GetComponentData<ProjectM.CritterSpawn>(local102, local100) //(EntityManager manager, Entity entity)
		ProjectM.PrefabGUID[] local104 = local103.CritterGUIDs
		System.Int32 local105 = local104.Length
		ProjectM.PrefabGUID local106 = local104[19]
		ProjectM.PrefabGUID[] local107 = local103.CritterGUIDs
		System.UInt32 local108 = local23 * local105
		local23 = local108
		ProjectM.PrefabGUID local109 = local107[local23]

		Unity.Entities.Entity local110 = .Item
		ulong local111 = 0

		Unity.Entities.EntityManager local112 = .EntityManager

		Unity.Transforms.Translation local113 = .GetComponentData<Unity.Transforms.Translation>()
		  = local113.
		ulong local114 = 0

		Unity.Mathematics.float3 local115 = Unity.Mathematics.math.normalizesafe()
		System.Single local116 = local115.z
		System.Single local118 = local103.OffsetStrength
		System.Int64 local120 = 1

		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkTileCollision> local121 = .GetBufferFromEntity<ProjectM.Terrain.ChunkTileCollision>(local23) //(Boolean isReadOnly)
		  = local121.
		System.Int64 local122 = 1

		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkGameplayHeights> local123 = .GetBufferFromEntity<ProjectM.Terrain.ChunkGameplayHeights>(local23) //(Boolean isReadOnly)
		  = local123.

		ProjectM.Tiles.TileMapCollisionMath/MapData local134 = ProjectM.Tiles.TileCollisionHelper.CreateMapData()
		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkTileCollision> local135 = local134._GetTileCollision
		  = local134.



	Generated Pseudocode:

	Declaring Type: ProjectM.GlobalCritterSpawnManager
	Unity.Entities.Entity GetLocalUser()
		ulong local2 = 0
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()
		throw new System.MissingMethodException()

		if (constant11 == 0)

		    if (local8 == 56)
		        return local7
		    endif
            
		    ulong local10 = 0

		    [instruction error - managed method being called is null]
		    return local9
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.GlobalCritterSpawnManager
	System.Void .ctor()
		this.PlayerVisionFrustumAngle = 35

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GlobalCritterSpawnManager
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 1
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.CritterGroup>()
		local7[0] = componentType
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob0_entityQuery = constant29
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local12 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local12, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.GlobalCritterSpawnManager/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.GlobalCritterSpawnManager/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.GlobalCritterSpawnManager/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local16 = 0
		ulong local17 = 0
		System.Int32 constant39 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant39' (constant value of type System.UInt16)}, local16, local17) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		System.Int64 local19 = 1
		Unity.Entities.EntityQueryDesc[] local20 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local20[0] = entityQueryDesc2
		System.Int64 local23 = 2
		Unity.Entities.ComponentType[] local24 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CritterSpawn>()
		local24[0] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.LocalToWorld>()
		local24[1] = componentType3
		entityQueryDesc2.All = local24

		[instruction error - managed method being called is null]
		this.<>FindValidCritterSpawns_entityQuery = constant61
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local30 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local30, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.GlobalCritterSpawnManager/ProjectM.<>c__DisplayClass_FindValidCritterSpawns.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.GlobalCritterSpawnManager/ProjectM.<>c__DisplayClass_FindValidCritterSpawns.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.GlobalCritterSpawnManager/ProjectM.<>c__DisplayClass_FindValidCritterSpawns.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		ulong local34 = 0
		ulong local35 = 0
		System.Int32 constant71 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("FindValidCritterSpawns", {'constant71' (constant value of type System.UInt16)}, local34, local35) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>FindValidCritterSpawns_profilerMarker = intPtr2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.GlobalCritterSpawnManager
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.CritterGroup>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.GlobalCritterSpawnManager
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForFindValidCritterSpawns_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.CritterSpawn>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.LocalToWorld>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.GlobalCritterSpawnManager
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00000450$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GlobalCritterSpawnManager
	static System.Void Initialize$<>c__DisplayClass_FindValidCritterSpawns_RunWithoutJobSystem_00000459$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


