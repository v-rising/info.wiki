Type: CastleBuildingDeadCleanup


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingDeadCleanup
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.CastleBuilding.Placement.GetPlacementResult/SystemData systemData = ProjectM.CastleBuilding.Placement.GetPlacementResult/SystemData.Create()
		this._PlacementSystemData = constant7
		ProjectM.Terrain.TerrainManager _TerrainManager = systemData._TerrainManager
		this._PlacementSystemData = _TerrainManager
		ProjectM.CastleBuilding.ApplyPlacementHistorySystem _ApplyPlacementHistorySystem = systemData._ApplyPlacementHistorySystem
		this._PlacementSystemData = _ApplyPlacementHistorySystem
		  = systemData.
		this._PlacementSystemData = _TerrainManager
		  = systemData.
		this._PlacementSystemData = _ApplyPlacementHistorySystem
		  = systemData.
		this._PlacementSystemData = _TerrainManager
		  = systemData.
		this._PlacementSystemData = _ApplyPlacementHistorySystem

		Unity.Entities.World world2 = base.World

		ProjectM.SpawnBarrier existingSystem = world2.GetExistingSystem<ProjectM.SpawnBarrier>()
		this._SpawnBarrier = existingSystem

		Unity.Entities.World world3 = base.World

		ProjectM.DestroyBarrier existingSystem2 = world3.GetExistingSystem<ProjectM.DestroyBarrier>()
		this._DestroyBarrier = existingSystem2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingDeadCleanup
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingDeadCleanup
	System.Void OnUpdate()
		ulong local5 = 0
		ProjectM.SpawnBarrier _SpawnBarrier = this._SpawnBarrier
		ProjectM.DestroyBarrier _DestroyBarrier = this._DestroyBarrier

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		ProjectM.CastleBuilding.Placement.FullPlacementJobData fullPlacementJobData = .CreateFullJobData()

		System.Boolean isReadOnly = base.IsReadOnly

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>CleanupCastleBuildingWhenDead_entityQuery = this.<>CleanupCastleBuildingWhenDead_entityQuery
		ulong local22 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.CastleBuilding.CastleBuildingDeadCleanup/ProjectM.CastleBuilding.<>c__DisplayClass_CleanupCastleBuildingWhenDead.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>CleanupCastleBuildingWhenDead_profilerMarker = this.<>CleanupCastleBuildingWhenDead_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.CastleBuilding.CastleBuildingDeadCleanup/ProjectM.CastleBuilding.<>c__DisplayClass_CleanupCastleBuildingWhenDead>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant26 != 0)
            goto INSN_182C9BFD2
        endif

		.WriteToDisplayClass()
		return
		throw new System.NullReferenceException()

		INSN_182C9BFD2:



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingDeadCleanup
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingDeadCleanup
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 3
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Tiles.RunCastleCleanupOnDeath>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Tiles.TileModel>()
		local7[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Dead>()
		local7[2] = componentType3
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>CleanupCastleBuildingWhenDead_entityQuery = constant32
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local14 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local14, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.CastleBuilding.CastleBuildingDeadCleanup/ProjectM.CastleBuilding.<>c__DisplayClass_CleanupCastleBuildingWhenDead.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.CastleBuilding.CastleBuildingDeadCleanup/ProjectM.CastleBuilding.<>c__DisplayClass_CleanupCastleBuildingWhenDead.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.CastleBuilding.CastleBuildingDeadCleanup/ProjectM.CastleBuilding.<>c__DisplayClass_CleanupCastleBuildingWhenDead.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local18 = 0
		ulong local19 = 0
		System.Int32 constant42 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("CleanupCastleBuildingWhenDead", {'constant42' (constant value of type System.UInt16)}, local18, local19) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>CleanupCastleBuildingWhenDead_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingDeadCleanup
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForCleanupCastleBuildingWhenDead_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Tiles.RunCastleCleanupOnDeath>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Tiles.TileModel>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Dead>()
		local4[2] = componentType3
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingDeadCleanup
	static System.Void Initialize$<>c__DisplayClass_CleanupCastleBuildingWhenDead_RunWithoutJobSystem_000000CD$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


