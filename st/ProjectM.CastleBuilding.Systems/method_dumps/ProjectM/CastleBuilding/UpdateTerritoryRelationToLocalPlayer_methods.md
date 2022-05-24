Type: UpdateTerritoryRelationToLocalPlayer


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer
	System.Void OnCreate()
		this._IsInBuildMode = False
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[2]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'LocalUser' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local1[0] = componentType

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'Controller' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		local1[1] = componentType2

		[instruction error - managed method being called is null]
		ulong local11 = 0
		this._LocalPlayerQuery = constant25

		..ctor(4, 4) //(Int32 capacity, Allocator allocator)
		ulong local12 = 0
		this._PreviousRelation = local11
		System.Int32 4 = 4

		..ctor(4) //(Allocator allocator)
		this._CachedTeamsChecked = local12

		Unity.Entities.World world = base.World

		ProjectM.CastleBuilding.TerritoryFloorSystem existingSystem = world.GetExistingSystem<ProjectM.CastleBuilding.TerritoryFloorSystem>()
		this._TerritoryFloorSystem = existingSystem
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer
	System.Void OnStartRunning()

		this.UpdateAllRelationsToLocalPlayer()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer
	System.Void OnDestroy()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		System.Int32 88 = 88

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local6 = 0

		.ScheduleTimeInitialize(this, local1) //(UpdateTerritoryRelationToLocalPlayer componentSystem, <>c__DisplayClass10_0& displayClass)

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0>(local6, <>OnUpdate_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		System.Int64 local14 = 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local6) //(IntPtr markerPtr)

		if (constant18 == 0)

		    if (local14 != 0)
		        System.UInt32 local16 = local14 - 1
		    endif
            

		    [instruction error - managed method being called is null]

		    Unity.Entities.EntityManager entityManager = .EntityManager

		    .DestroyEntity(<>OnUpdate_LambdaJob0_entityQuery) //(EntityQuery entityQuery)

		    if ( == 0)
                goto INSN_184BEE262
            endif

		    .UpdateAllRelationsToLocalPlayer()

		    INSN_184BEE262:

		    [instruction error - managed method being called is null]
		    System.Int32 88 = 88

		    .ScheduleTimeInitialize()

		    .CompleteDependency()
		    ulong local28 = 0

		    System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		    if (jobCompilerEnabled == False)
                goto INSN_184BEE2EA
            endif
		     += 8

		    INSN_184BEE2EA:
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob1>()

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (constant41 != 0)
                goto INSN_184BEE3A5
            endif

		    [instruction error - managed method being called is null]

		    if ( == 0)
                goto INSN_184BEE374
            endif

		    .HideTerritoryByDefault()

		    INSN_184BEE374:

		    .HandleBuildMode()
		    return
		endif
        

		INSN_184BEE3A5:



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer
	System.Void UpdateAllRelationsToLocalPlayer()
		Unity.Collections.NativeList`1<Unity.Entities.Entity> local1 = this._CachedTeamsChecked
		ulong local2 = 0
		ulong local3 = 0

		ProjectM.TeamChecker local4 = ProjectM.TeamChecker.Create()
		System.Int64 local5 = 2
		System.Int32 local6 = local4._GetUnitTeam.m_TypeIndex



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer
	System.Void HandleBuildMode()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local8 = 0

		System.Boolean boolean = base.HasSingleton<ProjectM.UI.BuildMenuState>()

		if (boolean != False)

		    ProjectM.UI.BuildMenuState singleton = .GetSingleton<ProjectM.UI.BuildMenuState>()
		    System.Boolean local11 = singleton == 0
		endif
        

		if (local8 == this._IsInBuildMode)
            goto INSN_184BECD7E
        endif
		this._IsInBuildMode = local8
		ulong local12 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)
		ulong local13 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)
		ulong local14 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)

		if (this._IsInBuildMode != local1)
            goto INSN_184BECAA6
        endif

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>HandleBuildMode_LambdaJob1_entityQuery = this.<>HandleBuildMode_LambdaJob1_entityQuery
		ulong local22 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled == False)
            goto INSN_184BECA2C
        endif
		 += 8

		INSN_184BECA2C:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/ProjectM.CastleBuilding.<>c__DisplayClass_HandleBuildMode_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>HandleBuildMode_LambdaJob1_profilerMarker = this.<>HandleBuildMode_LambdaJob1_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/ProjectM.CastleBuilding.<>c__DisplayClass_HandleBuildMode_LambdaJob1>()
		ulong local27 = 0

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant45 != 0)
            goto INSN_184BECD9A
        endif

		[instruction error - managed method being called is null]

		INSN_184BECAA6:

		.UpdateAllRelationsToLocalPlayer()
		. = 1

		[instruction error - managed method being called is null]

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local36 = 0

		System.Boolean jobCompilerEnabled2 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled2 == False)
            goto INSN_184BECB1E
        endif
		 += 8

		INSN_184BECB1E:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/ProjectM.CastleBuilding.<>c__DisplayClass_HandleBuildMode_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/ProjectM.CastleBuilding.<>c__DisplayClass_HandleBuildMode_LambdaJob0>()
		ulong local40 = 0

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant60 != 0)
            goto INSN_184BECDA5
        endif

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		if (length <= 0)
            goto INSN_184BECD4B
        endif

		System.Int32 item = .Item

		if (item == 0)
            goto INSN_184BECC1E
        endif

		if (item != 1)
            goto INSN_184BECC6D
        endif

		Unity.Entities.EntityManager entityManager = .EntityManager

		T item2 = .Item

		System.Boolean boolean2 = .RemoveComponent<Unity.Rendering.DisableRendering>(local14) //(Entity entity)

		INSN_184BECC1E:

		Unity.Entities.EntityManager entityManager2 = .EntityManager

		T item3 = .Item
		ulong local54 = 0

		System.Boolean boolean3 = .AddComponentData<Unity.Rendering.DisableRendering>(local14, local54) //(Entity entity, T componentData)

		INSN_184BECC6D:

		System.Int32 item4 = .Item

		if (item4 == 0)
            goto INSN_184BECCDE
        endif

		if (item4 != 1)
            goto INSN_184BECD30
        endif

		Unity.Entities.EntityManager entityManager3 = .EntityManager

		T item5 = .Item

		System.Boolean boolean4 = .RemoveComponent<Unity.Rendering.DisableRendering>()

		INSN_184BECCDE:

		Unity.Entities.EntityManager entityManager4 = .EntityManager

		T item6 = .Item

		System.Boolean boolean5 = .AddComponentData<Unity.Rendering.DisableRendering>()

		INSN_184BECD30:
		local40 += 1

		System.Int32 length2 = .Length

		INSN_184BECD4B:

		.Dispose()

		.Dispose()

		.Dispose()

		INSN_184BECD7E:
		return

		INSN_184BECD9A:

		INSN_184BECDA5:



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer
	System.Void HideTerritoryByDefault()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local6 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)
		ulong local7 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)
		ulong local8 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		.ScheduleTimeInitialize(this, local6) //(UpdateTerritoryRelationToLocalPlayer componentSystem, <>c__DisplayClass13_0& displayClass)

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>HideTerritoryByDefault_LambdaJob0_entityQuery = this.<>HideTerritoryByDefault_LambdaJob0_entityQuery
		ulong local16 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/ProjectM.CastleBuilding.<>c__DisplayClass_HideTerritoryByDefault_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>HideTerritoryByDefault_LambdaJob0_profilerMarker = this.<>HideTerritoryByDefault_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/ProjectM.CastleBuilding.<>c__DisplayClass_HideTerritoryByDefault_LambdaJob0>()
		ulong local21 = 0

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant35 != 0)
            goto INSN_184BED22A
        endif

		.WriteToDisplayClass(local6) //(<>c__DisplayClass13_0& displayClass)

		System.Int32 length = .Length

		if (length <= 0)
            goto INSN_184BED1DB
        endif

		System.Int32 item = .Item

		if (item == 0)
            goto INSN_184BED0AE
        endif

		if (item != 1)
            goto INSN_184BED0FD
        endif

		Unity.Entities.EntityManager entityManager = .EntityManager

		T item2 = .Item

		System.Boolean boolean = .RemoveComponent<Unity.Rendering.DisableRendering>(local8) //(Entity entity)

		INSN_184BED0AE:

		Unity.Entities.EntityManager entityManager2 = .EntityManager

		T item3 = .Item
		ulong local35 = 0

		System.Boolean boolean2 = .AddComponentData<Unity.Rendering.DisableRendering>(local8, local35) //(Entity entity, T componentData)

		INSN_184BED0FD:

		System.Int32 item4 = .Item

		if (item4 == 0)
            goto INSN_184BED16E
        endif

		if (item4 != 1)
            goto INSN_184BED1C0
        endif

		Unity.Entities.EntityManager entityManager3 = .EntityManager

		T item5 = .Item

		System.Boolean boolean3 = .RemoveComponent<Unity.Rendering.DisableRendering>()

		INSN_184BED16E:

		Unity.Entities.EntityManager entityManager4 = .EntityManager

		T item6 = .Item

		System.Boolean boolean4 = .AddComponentData<Unity.Rendering.DisableRendering>()

		INSN_184BED1C0:
		local21 += 1

		System.Int32 length2 = .Length

		INSN_184BED1DB:

		.Dispose()

		.Dispose()

		.Dispose()
		return

		INSN_184BED22A:



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer
	Unity.Entities.Entity GetLocalPlayer()
		ulong local2 = 0
		ulong local3 = 0
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<ProjectM.Controller> nativeArray = .ToComponentDataArray<ProjectM.Controller>()

		if ( > local2)
		      = .

		    System.Boolean boolean = .TryGetSyncedEntity(local2) //(Entity& entity)

		    if (boolean != False)
		    else
		    endif
            
		    throw new System.MissingMethodException()

		    if (constant16 != 0)
                goto INSN_184BEC79C
            endif

		    if (local12 == 0)
                goto INSN_184BEC78A
            endif
		    System.UInt32 local14 = local12 - 1

		    if ( != 74)
                goto INSN_184BEC78A
            endif
		    return local2

		    INSN_184BEC78A:
		    ulong local15 = 0

		    [instruction error - managed method being called is null]
		    return local2

		    INSN_184BEC79C:



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 1
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.ClanEvents_Server/ClanModifiedEvent>()
		local7[0] = componentType
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob0_entityQuery = constant40
		this._ClanModifiedEventQuery = constant41
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local12 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local12, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local13 = 0
		ulong local14 = 0
		ulong local15 = 0
		System.Int32 constant47 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant47' (constant value of type System.UInt16)}, local13, local15) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		System.Int64 local17 = 1
		Unity.Entities.EntityQueryDesc[] local18 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local18[0] = entityQueryDesc2
		System.Int64 local21 = 2
		Unity.Entities.ComponentType[] local22 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.CastleBuilding.TerritoryTile>()
		local22[0] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CastleBuilding.CastleFloor>()
		local22[1] = componentType3
		entityQueryDesc2.All = local22

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob1_entityQuery = constant66
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local28 = 0

		jobChunkRunWithoutJobSystemDelegate2..ctor(local28, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		ulong local32 = 0
		ulong local33 = 0
		System.Int32 constant76 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob1", {'constant76' (constant value of type System.UInt16)}, local32, local33) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob1_profilerMarker = intPtr2
		System.Int64 local35 = 1
		Unity.Entities.EntityQueryDesc[] local36 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc3 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc3..ctor()
		local36[0] = entityQueryDesc3
		System.Int64 local39 = 2
		Unity.Entities.ComponentType[] local40 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.CastleBuilding.TerritoryTile>()
		local40[0] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CastleBuilding.CastleFloor>()
		local40[1] = componentType5
		entityQueryDesc3.All = local40

		[instruction error - managed method being called is null]
		this.<>HandleBuildMode_LambdaJob0_entityQuery = constant95
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local46 = 0

		jobChunkRunWithoutJobSystemDelegate4..ctor(local46, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/ProjectM.CastleBuilding.<>c__DisplayClass_HandleBuildMode_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/ProjectM.CastleBuilding.<>c__DisplayClass_HandleBuildMode_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate5 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/ProjectM.CastleBuilding.<>c__DisplayClass_HandleBuildMode_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate5
		ulong local50 = 0
		ulong local51 = 0
		System.Int32 constant105 = 1

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("HandleBuildMode_LambdaJob0", {'constant105' (constant value of type System.UInt16)}, local50, local51) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>HandleBuildMode_LambdaJob0_profilerMarker = intPtr3

		if (constant106 == local14)
		endif
        
		System.Int64 local53 = 1
		Unity.Entities.EntityQueryDesc[] local54 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc4 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc4..ctor()
		local54[0] = entityQueryDesc4
		System.Int64 local57 = 2
		Unity.Entities.ComponentType[] local58 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadWrite<ProjectM.CastleBuilding.TerritoryTile>()
		local58[0] = componentType6

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CastleBuilding.CastleFloor>()
		local58[1] = componentType7
		entityQueryDesc4.All = local58

		[instruction error - managed method being called is null]
		this.<>HandleBuildMode_LambdaJob1_entityQuery = constant124
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate6 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local64 = 0

		jobChunkRunWithoutJobSystemDelegate6..ctor(local64, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/ProjectM.CastleBuilding.<>c__DisplayClass_HandleBuildMode_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate6
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/ProjectM.CastleBuilding.<>c__DisplayClass_HandleBuildMode_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate7 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst3) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/ProjectM.CastleBuilding.<>c__DisplayClass_HandleBuildMode_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate7
		ulong local68 = 0
		ulong local69 = 0
		System.Int32 constant134 = 1

		System.IntPtr intPtr4 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("HandleBuildMode_LambdaJob1", {'constant134' (constant value of type System.UInt16)}, local68, local69) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>HandleBuildMode_LambdaJob1_profilerMarker = intPtr4
		System.Int64 local71 = 1
		Unity.Entities.EntityQueryDesc[] local72 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc5 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc5..ctor()
		local72[0] = entityQueryDesc5
		System.Int64 local75 = 2
		Unity.Entities.ComponentType[] local76 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.ReadWrite<ProjectM.CastleBuilding.TerritoryTile>()
		local76[0] = componentType8

		Unity.Entities.ComponentType componentType9 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CastleBuilding.CastleFloor>()
		local76[1] = componentType9
		entityQueryDesc5.All = local76

		[instruction error - managed method being called is null]
		this.<>HideTerritoryByDefault_LambdaJob0_entityQuery = constant153
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate8 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local82 = 0

		jobChunkRunWithoutJobSystemDelegate8..ctor(local82, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/ProjectM.CastleBuilding.<>c__DisplayClass_HideTerritoryByDefault_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate8
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst4 = ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/ProjectM.CastleBuilding.<>c__DisplayClass_HideTerritoryByDefault_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate9 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst4) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer/ProjectM.CastleBuilding.<>c__DisplayClass_HideTerritoryByDefault_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate9
		ulong local86 = 0
		ulong local87 = 0
		System.Int32 constant163 = 1

		System.IntPtr intPtr5 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("HideTerritoryByDefault_LambdaJob0", {'constant163' (constant value of type System.UInt16)}, local86, local87) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>HideTerritoryByDefault_LambdaJob0_profilerMarker = intPtr5
		System.Int64 local89 = 1
		Unity.Entities.ComponentType[] local90 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType10 = Unity.Entities.ComponentType.ReadOnly<ProjectM.UI.BuildMenuState>()
		local90[0] = componentType10

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_BuildMenuState_3 = constant171
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.ClanEvents_Server/ClanModifiedEvent>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob1_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.CastleBuilding.TerritoryTile>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CastleBuilding.CastleFloor>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForHandleBuildMode_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.CastleBuilding.TerritoryTile>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CastleBuilding.CastleFloor>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForHandleBuildMode_LambdaJob1_From(Unity.Entities.ComponentSystemBase componentSystem)

		if (constant1 == 0)
		endif
        
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.CastleBuilding.TerritoryTile>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CastleBuilding.CastleFloor>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForHideTerritoryByDefault_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.CastleBuilding.TerritoryTile>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CastleBuilding.CastleFloor>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob1_RunWithoutJobSystem_000001A5$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer
	static System.Void Initialize$<>c__DisplayClass_HandleBuildMode_LambdaJob0_RunWithoutJobSystem_000001AE$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer
	static System.Void Initialize$<>c__DisplayClass_HandleBuildMode_LambdaJob1_RunWithoutJobSystem_000001B7$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.UpdateTerritoryRelationToLocalPlayer
	static System.Void Initialize$<>c__DisplayClass_HideTerritoryByDefault_LambdaJob0_RunWithoutJobSystem_000001C0$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


