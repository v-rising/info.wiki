Type: WorldLoadingManagerSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldLoadingManagerSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		Unity.Scenes.SceneSystem existingSystem = world.GetExistingSystem<Unity.Scenes.SceneSystem>()
		this._SceneSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.Terrain.TerrainManager existingSystem2 = world2.GetExistingSystem<ProjectM.Terrain.TerrainManager>()
		this._TerrainManager = existingSystem2

		Unity.Entities.World world3 = base.World

		System.Boolean isServerWorld = ProjectM.WorldUtility.IsServerWorld(world3) //(World world)
		this._IsServer = isServerWorld
		System.Int32 4 = 4

		world3..ctor(128, 4) //(Int32 capacity, Allocator allocator)
		this._Travellers = 
		System.Int32 4 = 4

		world3..ctor(0x640, 4) //(Int32 capacity, Allocator allocator)
		this._LoadedChunks = 
		System.Int32 4 = 4

		world3..ctor(0x640, 4) //(Int32 capacity, Allocator allocator)
		this._NonLoadedChunks = 
		System.Int32 4 = 4

		world3..ctor(4) //(Allocator allocator)
		this._ChunkLoaders = 
		System.Int32 4 = 4

		world3..ctor(4) //(Allocator allocator)
		ulong local16 = 0
		this._AdjacentChunks = 
		System.Int32 4 = 4

		world3..ctor(4) //(Allocator allocator)
		this._ChunkPortals = 

		base.RequireSingletonForUpdate<ProjectM.GameDataInitializedSingleton>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldLoadingManagerSystem
	System.Void OnDestroy()

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldLoadingManagerSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		System.Int64 local3 = 164
		ulong local4 = 0
		ulong local5 = 0
		ulong local6 = 0
		System.Int64 local7 = 304
		ulong local8 = 0
		System.Int64 local9 = 256

		.Clear()

		.Clear()

		.Clear()

		.Clear()

		.Clear()

		.Clear()
		Unity.Collections.NativeList`1<ProjectM.Terrain.WorldLoadingManagerSystem/ChunkLoader> local10 = this._ChunkLoaders
		Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,Unity.Mathematics.float3> local11 = this._Travellers
		Unity.Collections.NativeList`1<ProjectM.Terrain.WorldLoadingManagerSystem/ChunkPortalLink> local12 = this._ChunkPortals
		Unity.Collections.NativeHashMap`2<ProjectM.Terrain.TerrainChunk,Unity.Entities.Entity> local13 = this._LoadedChunks
		Unity.Collections.NativeHashMap`2<ProjectM.Terrain.TerrainChunk,ProjectM.Terrain.WorldLoadingManagerSystem/ChunkLoadingData> local14 = this._NonLoadedChunks
		Unity.Collections.NativeList`1<ProjectM.Terrain.TerrainChunk> local15 = this._AdjacentChunks
		System.Int64 local16 = 1

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> local17 = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache local18 = local17.m_Cache
		System.Int64 local19 = 1

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Team> local20 = .GetComponentDataFromEntity<ProjectM.Team>()
		Unity.Entities.LookupCache local21 = local20.m_Cache
		ulong local22 = 0

		this.FindTravellingPlayers()

		this.FindChunkLoaders()
		ulong local26 = 0

		this.FindChunkPortals(local12) //(NativeList`1 chunkPortals)
		ulong local27 = 0

		this.FindNonLoadedChunks(local13, local14) //(NativeHashMap`2 loadedChunks, NativeHashMap`2 nonLoadedChunks)
		System.Int32 4 = 4
		System.Int32 3 = 3

		..ctor(4, 3) //(Int32 initialCapacity, Allocator allocator)
		ulong local28 = 0

		ProjectM.TeamChecker local29 = ProjectM.TeamChecker.Create()
		System.Int32 2 = 2
		System.Int32 local30 = local29._GetUnitTeam.m_TypeIndex



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldLoadingManagerSystem
	System.Void FindTravellingPlayers()
		. = 18446744073709551614
		System.Int32 120 = 120
		System.Int32 120 = 120
		ulong local3 = 0
		ulong local4 = 0
		ulong local5 = 0
		Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,Unity.Mathematics.float3> _Travellers = this._Travellers

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.User> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Network.User>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ControlledBy> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.ControlledBy>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache

		System.Boolean boolean = base.System.Collections.Generic.ICollection<T>.get_IsReadOnly()
		System.Int32 120 = 120

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>FindTravellingEntities_TravelBuff_entityQuery = this.<>FindTravellingEntities_TravelBuff_entityQuery
		ulong local21 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_FindTravellingEntities_TravelBuff.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>FindTravellingEntities_TravelBuff_profilerMarker = this.<>FindTravellingEntities_TravelBuff_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_FindTravellingEntities_TravelBuff>()
		System.Int64 local27 = 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant30 != 0)
            goto INSN_182B26937
        endif

		if (local27 == 0)
            goto INSN_182B2682A
        endif
		System.UInt32 local29 = local27 - 1

		INSN_182B2682A:

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		System.Int32 120 = 120

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local35 = 0

		System.Boolean jobCompilerEnabled2 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled2 == False)
            goto INSN_182B268A2
        endif
		 += 8

		INSN_182B268A2:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_FindTravellingEntities_TeleportBuff.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_FindTravellingEntities_TeleportBuff>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant47 != 0)
            goto INSN_182B26942
        endif

		[instruction error - managed method being called is null]
		return

		INSN_182B26937:

		INSN_182B26942:



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldLoadingManagerSystem
	System.Void FindChunkLoaders(Unity.Collections.NativeList`1<ProjectM.Terrain.WorldLoadingManagerSystem/ChunkLoader> chunkLoaders, Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,Unity.Mathematics.float3> travellers, Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> translations, Unity.Entities.ComponentDataFromEntity`1<ProjectM.Team> teams)
		ulong local6 = 0
		ulong local7 = 0
		System.Int32 120 = 120
		System.Int32 80 = 80
		Unity.Entities.LookupCache m_Cache = translations.m_Cache

		if (this._IsServer == local7)

		    System.Boolean boolean = base.HasSingleton<ProjectM.Network.LocalUser>()

		    if (boolean != False)

		        Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		        Unity.Entities.EntityManager entityManager = base.EntityManager

		        System.Boolean boolean2 = .HasComponent<ProjectM.Network.InputCommandDataProxy>(singletonEntity) //(Entity entity)

		        if (boolean2 != False)

		            Unity.Entities.EntityManager entityManager2 = base.EntityManager

		            ProjectM.Network.InputCommandDataProxy componentData = .GetComponentData<ProjectM.Network.InputCommandDataProxy>()
		              = componentData.

		            System.Boolean boolean3 = .TryGetSyncedEntity(local7) //(Entity& entity)

		            if (boolean3 != False)

		                Unity.Entities.EntityManager entityManager3 = base.EntityManager

		                System.Boolean boolean4 = .HasComponent<ProjectM.Network.ClientNetworkSnapshotState>(local7) //(Entity entity)

		                if (boolean4 != False)

		                    Unity.Entities.EntityManager entityManager4 = base.EntityManager

		                    ProjectM.Network.ClientNetworkSnapshotState componentData2 = .GetComponentData<ProjectM.Network.ClientNetworkSnapshotState>(local7) //(Entity entity)

		                    if (componentData2 > 0)

		                        ProjectM.Controller component = .GetComponent<ProjectM.Controller>()
		                        System.Int32 version = component.PreviouslyControlled.Version

		                        System.Boolean boolean5 = .TryGetSyncedEntity(local7) //(Entity& entity)

		                        if (boolean5 != False)

		                            Unity.Entities.EntityManager entityManager5 = base.EntityManager

		                            System.Boolean boolean6 = .HasComponent<ProjectM.Network.InputCommandState>(local7) //(Entity entity)

		                            if (boolean6 != False)

		                                Unity.Entities.EntityManager entityManager6 = base.EntityManager

		                                System.Boolean boolean7 = .HasComponent<ProjectM.Team>(singletonEntity) //(Entity entity)

		                                if (boolean7 != False)

		                                    Unity.Entities.EntityManager entityManager7 = base.EntityManager

		                                    ProjectM.Team componentData3 = .GetComponentData<ProjectM.Team>()
		                                      = componentData3.

		                                    ..ctor()
		                                endif
                                        

		                                Unity.Entities.EntityManager entityManager8 = base.EntityManager

		                                ProjectM.Network.InputCommandState componentData4 = .GetComponentData<ProjectM.Network.InputCommandState>()

		                                .Add()

		                                System.Boolean boolean8 = .TryGetValue(local7, local6) //(TKey key, TValue& item)

		                                if (boolean8 != False)
                                            goto INSN_182B25D14
                                        endif

		                                .Add(local6) //(T& value)
		                            endif
                                    

		                            System.Boolean boolean9 = base.HasSingleton<ProjectM.CameraTarget>()

		                            if (boolean9 == False)
                                        goto INSN_182B2612F
                                    endif

		                            Unity.Entities.Entity singletonEntity2 = .GetSingletonEntity()

		                            Unity.Entities.EntityManager entityManager9 = base.EntityManager

		                            System.Boolean boolean10 = .HasComponent<ProjectM.TopdownCamera>(singletonEntity2) //(Entity entity)

		                            if (boolean10 != False)
                                        goto INSN_182B2612F
                                    endif

		                            Unity.Entities.EntityManager entityManager10 = base.EntityManager

		                            ProjectM.CameraTarget componentData5 = .GetComponentData<ProjectM.CameraTarget>(singletonEntity2) //(Entity entity)

		                            Unity.Entities.EntityManager entityManager11 = base.EntityManager

		                            System.Boolean boolean11 = .HasComponent<Unity.Transforms.Translation>(singletonEntity2) //(Entity entity)

		                            if (boolean11 == False)
                                        goto INSN_182B2612F
                                    endif

		                            System.Boolean boolean12 = .TryGetValue(singletonEntity2, local6) //(TKey key, TValue& item)

		                            if (boolean12 != False)
                                        goto INSN_182B25E3B
                                    endif

		                            Unity.Entities.EntityManager entityManager12 = base.EntityManager

		                            Unity.Transforms.Translation componentData6 = .GetComponentData<Unity.Transforms.Translation>()
		                              = componentData6.

		                            INSN_182B25E3B:

		                            Unity.Entities.EntityManager entityManager13 = base.EntityManager

		                            System.Boolean boolean13 = .HasComponent<ProjectM.Team>(singletonEntity2) //(Entity entity)

		                            if (boolean13 == False)
                                        goto INSN_182B25EEC
                                    endif

		                            Unity.Entities.EntityManager entityManager14 = base.EntityManager

		                            ProjectM.Team componentData7 = .GetComponentData<ProjectM.Team>()
		                              = componentData7.

		                            ..ctor()

		                            INSN_182B25EEC:

		                            .Add()
		                        else

		                            System.Boolean boolean14 = base.System.Collections.Generic.ICollection<T>.get_IsReadOnly()
		                            System.Int32 120 = 120

		                            .ScheduleTimeInitialize()

		                            base.CompleteDependency()
		                            Unity.Entities.EntityQuery <>FindPlayerPositions_entityQuery = this.<>FindPlayerPositions_entityQuery
		                            ulong local84 = 0

		                            System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		                            if (jobCompilerEnabled != False)
		                                 += 8
		                            endif
                                    
		                            Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_FindPlayerPositions.s_RunWithoutJobSystemDelegateFieldNoBurst
		                            Unity.Profiling.ProfilerMarker <>FindPlayerPositions_profilerMarker = this.<>FindPlayerPositions_profilerMarker

		                            Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		                            Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_FindPlayerPositions>()
		                            System.Int64 local90 = 1

		                            Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		                            if (constant126 != 0)
                                        goto INSN_182B26146
                                    endif

		                            if (local90 == 0)
                                        goto INSN_182B26035
                                    endif
		                            System.UInt32 local92 = local90 - 1

		                            INSN_182B26035:

		                            .WriteToDisplayClass()

		                            [instruction error - managed method being called is null]
		                            System.Int32 80 = 80

		                            .ScheduleTimeInitialize()

		                            .CompleteDependency()
		                            ulong local98 = 0

		                            System.Boolean jobCompilerEnabled2 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		                            if (jobCompilerEnabled2 == False)
                                        goto INSN_182B260B3
                                    endif
		                             += 8

		                            INSN_182B260B3:
		                            Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_FindSpawnPositions.s_RunWithoutJobSystemDelegateFieldNoBurst

		                            Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		                            Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_FindSpawnPositions>()

		                            Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		                            if (constant143 != 0)
                                        goto INSN_182B26151
                                    endif

		                            .WriteToDisplayClass()
		                        endif
                                
		                        return

		                        INSN_182B26146:

		                        INSN_182B26151:



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldLoadingManagerSystem
	System.Void FindNonLoadedChunks(Unity.Collections.NativeHashMap`2<ProjectM.Terrain.TerrainChunk,Unity.Entities.Entity> loadedChunks, Unity.Collections.NativeHashMap`2<ProjectM.Terrain.TerrainChunk,ProjectM.Terrain.WorldLoadingManagerSystem/ChunkLoadingData> nonLoadedChunks)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0

		System.Boolean boolean = base.System.Collections.Generic.ICollection<T>.get_IsReadOnly()
		ulong local9 = 0

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>FindChunks_entityQuery = this.<>FindChunks_entityQuery
		ulong local13 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_FindChunks.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>FindChunks_profilerMarker = this.<>FindChunks_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_FindChunks>(local9, <>FindChunks_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		System.Int64 local19 = 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local9) //(IntPtr markerPtr)

		if (constant18 != 0)
            goto INSN_182B265F9
        endif

		if (local19 == 0)
            goto INSN_182B264C6
        endif
		System.UInt32 local21 = local19 - 1

		INSN_182B264C6:

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		ulong local24 = 0

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local27 = 0

		System.Boolean jobCompilerEnabled2 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled2 == False)
            goto INSN_182B26561
        endif
		 += 8

		INSN_182B26561:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_IdentifyLoadedChunks.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_IdentifyLoadedChunks>(local24, <>FindChunks_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst2) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local24) //(IntPtr markerPtr)

		if (constant33 != 0)
            goto INSN_182B26604
        endif

		[instruction error - managed method being called is null]
		return

		INSN_182B265F9:

		INSN_182B26604:



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldLoadingManagerSystem
	System.Void FindChunkPortals(Unity.Collections.NativeList`1<ProjectM.Terrain.WorldLoadingManagerSystem/ChunkPortalLink> chunkPortals)
		ulong local3 = 0

		System.Boolean boolean = base.System.Collections.Generic.ICollection<T>.get_IsReadOnly()
		ulong local8 = 0

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>FindChunkPortals_entityQuery = this.<>FindChunkPortals_entityQuery
		ulong local12 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_FindChunkPortals.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>FindChunkPortals_profilerMarker = this.<>FindChunkPortals_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_FindChunkPortals>(local8, <>FindChunkPortals_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local8) //(IntPtr markerPtr)

		if (constant15 != 0)
            goto INSN_182B262DC
        endif

		[instruction error - managed method being called is null]
		return

		INSN_182B262DC:



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldLoadingManagerSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldLoadingManagerSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate jobRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate()
		ulong local4 = 0

		jobRunWithoutJobSystemDelegate..ctor(local4, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_CalculateChunksToSpawn.s_RunWithoutJobSystemDelegateFieldNoBurst = jobRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_CalculateChunksToSpawn.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate jobRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_CalculateChunksToSpawn.s_RunWithoutJobSystemDelegateFieldNoBurst = jobRunWithoutJobSystemDelegate2
		ulong local8 = 0
		ulong local9 = 0
		ulong local10 = 0
		System.Int32 constant41 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("CalculateChunksToSpawn", {'constant41' (constant value of type System.UInt16)}, local8, local10) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>CalculateChunksToSpawn_profilerMarker = intPtr
		System.Int64 local12 = 1
		Unity.Entities.EntityQueryDesc[] local13 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local13[0] = entityQueryDesc
		System.Int64 local16 = 2
		Unity.Entities.ComponentType[] local17 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local17[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.TravelBuff>()
		local17[1] = componentType2
		entityQueryDesc.All = local17

		[instruction error - managed method being called is null]
		this.<>FindTravellingEntities_TravelBuff_entityQuery = constant60
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local23 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local23, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_FindTravellingEntities_TravelBuff.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_FindTravellingEntities_TravelBuff.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_FindTravellingEntities_TravelBuff.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local27 = 0
		ulong local28 = 0
		System.Int32 constant70 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("FindTravellingEntities_TravelBuff", {'constant70' (constant value of type System.UInt16)}, local27, local28) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>FindTravellingEntities_TravelBuff_profilerMarker = intPtr2
		System.Int64 local30 = 1
		Unity.Entities.EntityQueryDesc[] local31 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local31[0] = entityQueryDesc2
		System.Int64 local34 = 2
		Unity.Entities.ComponentType[] local35 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local35[0] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.TeleportBuff>()
		local35[1] = componentType4
		entityQueryDesc2.All = local35

		[instruction error - managed method being called is null]
		this.<>FindTravellingEntities_TeleportBuff_entityQuery = constant89
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local41 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local41, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_FindTravellingEntities_TeleportBuff.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_FindTravellingEntities_TeleportBuff.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst3) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_FindTravellingEntities_TeleportBuff.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		ulong local45 = 0
		ulong local46 = 0
		System.Int32 constant99 = 1

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("FindTravellingEntities_TeleportBuff", {'constant99' (constant value of type System.UInt16)}, local45, local46) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>FindTravellingEntities_TeleportBuff_profilerMarker = intPtr3
		System.Int64 local48 = 1
		Unity.Entities.EntityQueryDesc[] local49 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc3 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc3..ctor()
		local49[0] = entityQueryDesc3
		System.Int64 local52 = 2
		Unity.Entities.ComponentType[] local53 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local53[0] = componentType5

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Controller>()
		local53[1] = componentType6
		entityQueryDesc3.All = local53

		[instruction error - managed method being called is null]
		this.<>FindPlayerPositions_entityQuery = constant118
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate5 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local59 = 0

		jobChunkRunWithoutJobSystemDelegate5..ctor(local59, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_FindPlayerPositions.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate5
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst4 = ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_FindPlayerPositions.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate6 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst4) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_FindPlayerPositions.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate6
		ulong local63 = 0
		ulong local64 = 0
		System.Int32 constant128 = 1

		System.IntPtr intPtr4 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("FindPlayerPositions", {'constant128' (constant value of type System.UInt16)}, local63, local64) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>FindPlayerPositions_profilerMarker = intPtr4
		System.Int64 local66 = 1
		Unity.Entities.EntityQueryDesc[] local67 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc4 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc4..ctor()
		local67[0] = entityQueryDesc4
		System.Int64 local70 = 2
		Unity.Entities.ComponentType[] local71 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadOnly<ProjectM.SpawnCharacter>()
		local71[0] = componentType7

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local71[1] = componentType8
		entityQueryDesc4.All = local71

		[instruction error - managed method being called is null]
		this.<>FindSpawnPositions_entityQuery = constant147
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate7 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local77 = 0

		jobChunkRunWithoutJobSystemDelegate7..ctor(local77, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_FindSpawnPositions.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate7
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst5 = ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_FindSpawnPositions.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate8 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst5) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_FindSpawnPositions.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate8
		ulong local81 = 0
		ulong local82 = 0
		System.Int32 constant157 = 1

		System.IntPtr intPtr5 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("FindSpawnPositions", {'constant157' (constant value of type System.UInt16)}, local81, local82) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>FindSpawnPositions_profilerMarker = intPtr5
		System.Int64 local84 = 1
		Unity.Entities.EntityQueryDesc[] local85 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc5 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc5..ctor()
		local85[0] = entityQueryDesc5
		System.Int64 local88 = 2
		Unity.Entities.ComponentType[] local89 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType9 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.TerrainManager/ProcessedMetadataTag>()
		local89[0] = componentType9

		Unity.Entities.ComponentType componentType10 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.TerrainChunkMetadata>()
		local89[1] = componentType10
		entityQueryDesc5.All = local89

		[instruction error - managed method being called is null]
		this.<>FindChunks_entityQuery = constant176
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate9 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local95 = 0

		jobChunkRunWithoutJobSystemDelegate9..ctor(local95, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_FindChunks.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate9
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst6 = ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_FindChunks.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate10 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst6) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_FindChunks.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate10
		ulong local99 = 0
		ulong local100 = 0
		System.Int32 constant186 = 1

		System.IntPtr intPtr6 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("FindChunks", {'constant186' (constant value of type System.UInt16)}, local99, local100) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>FindChunks_profilerMarker = intPtr6
		System.Int64 local102 = 1
		Unity.Entities.EntityQueryDesc[] local103 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc6 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc6..ctor()
		local103[0] = entityQueryDesc6
		System.Int64 local106 = 1
		Unity.Entities.ComponentType[] local107 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType11 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.LoadTerrainChunkRequest>()
		local107[0] = componentType11
		entityQueryDesc6.All = local107
		System.Int64 local109 = 1
		Unity.Entities.ComponentType[] local110 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType12 = Unity.Entities.ComponentType.ReadWrite<Unity.Entities.SceneTag>()
		local110[0] = componentType12
		entityQueryDesc6.None = local110

		[instruction error - managed method being called is null]
		this.<>IdentifyLoadedChunks_entityQuery = constant207
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate11 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local115 = 0

		jobChunkRunWithoutJobSystemDelegate11..ctor(local115, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_IdentifyLoadedChunks.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate11
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst7 = ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_IdentifyLoadedChunks.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate12 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst7) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_IdentifyLoadedChunks.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate12
		ulong local119 = 0
		ulong local120 = 0
		System.Int32 constant217 = 1

		System.IntPtr intPtr7 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("IdentifyLoadedChunks", {'constant217' (constant value of type System.UInt16)}, local119, local120) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>IdentifyLoadedChunks_profilerMarker = intPtr7
		System.Int64 local122 = 1
		Unity.Entities.EntityQueryDesc[] local123 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc7 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc7..ctor()
		local123[0] = entityQueryDesc7
		System.Int64 local126 = 2
		Unity.Entities.ComponentType[] local127 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType13 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local127[0] = componentType13

		Unity.Entities.ComponentType componentType14 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ChunkPortal>()
		local127[1] = componentType14
		entityQueryDesc7.All = local127

		[instruction error - managed method being called is null]
		this.<>FindChunkPortals_entityQuery = constant236
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate13 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local133 = 0

		jobChunkRunWithoutJobSystemDelegate13..ctor(local133, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_FindChunkPortals.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate13
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst8 = ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_FindChunkPortals.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate14 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst8) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_FindChunkPortals.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate14
		ulong local137 = 0
		ulong local138 = 0
		System.Int32 constant246 = 1

		System.IntPtr intPtr8 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("FindChunkPortals", {'constant246' (constant value of type System.UInt16)}, local137, local138) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>FindChunkPortals_profilerMarker = intPtr8
		System.Int64 local140 = 1
		Unity.Entities.ComponentType[] local141 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType15 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalUser>()
		local141[0] = componentType15

		[instruction error - managed method being called is null]
		System.Int64 local144 = 1
		this._SingletonEntityQuery_LocalUser_8 = constant251
		Unity.Entities.ComponentType[] local145 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType16 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CameraTarget>()
		local145[0] = componentType16

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_CameraTarget_9 = constant259
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldLoadingManagerSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForFindTravellingEntities_TravelBuff_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.TravelBuff>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldLoadingManagerSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForFindTravellingEntities_TeleportBuff_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.TeleportBuff>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldLoadingManagerSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForFindPlayerPositions_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Controller>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldLoadingManagerSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForFindSpawnPositions_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.SpawnCharacter>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldLoadingManagerSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForFindChunks_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.TerrainManager/ProcessedMetadataTag>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.TerrainChunkMetadata>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldLoadingManagerSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForIdentifyLoadedChunks_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.LoadTerrainChunkRequest>()
		local4[0] = componentType
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local6 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<Unity.Entities.SceneTag>()
		local6[0] = componentType2
		entityQueryDesc.None = local6

		[instruction error - managed method being called is null]
		componentSystem. = constant32
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldLoadingManagerSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForFindChunkPortals_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ChunkPortal>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldLoadingManagerSystem
	static System.Void Initialize$<>c__DisplayClass_CalculateChunksToSpawn_RunWithoutJobSystem_000003D0$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldLoadingManagerSystem
	static System.Void Initialize$<>c__DisplayClass_FindTravellingEntities_TravelBuff_RunWithoutJobSystem_000003D7$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldLoadingManagerSystem
	static System.Void Initialize$<>c__DisplayClass_FindTravellingEntities_TeleportBuff_RunWithoutJobSystem_000003E0$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldLoadingManagerSystem
	static System.Void Initialize$<>c__DisplayClass_FindPlayerPositions_RunWithoutJobSystem_000003E9$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldLoadingManagerSystem
	static System.Void Initialize$<>c__DisplayClass_FindSpawnPositions_RunWithoutJobSystem_000003F2$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldLoadingManagerSystem
	static System.Void Initialize$<>c__DisplayClass_FindChunks_RunWithoutJobSystem_000003FB$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldLoadingManagerSystem
	static System.Void Initialize$<>c__DisplayClass_IdentifyLoadedChunks_RunWithoutJobSystem_00000404$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldLoadingManagerSystem
	static System.Void Initialize$<>c__DisplayClass_FindChunkPortals_RunWithoutJobSystem_0000040D$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


