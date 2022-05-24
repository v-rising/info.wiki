Type: FeedInteractionProgressSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.FeedInteractionProgressSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.GameDataSystem existingSystem = world.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = existingSystem
		ulong local4 = 0

		..ctor(4, 4) //(Int32 initialCapacity, Allocator allocator)
		this._CachedTeamsChecked = local4
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.FeedInteractionProgressSystem
	System.Void OnStartRunning()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'UICanvasBase' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local1[0] = componentType

		[instruction error - managed method being called is null]

		base.RequireForUpdate()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.FeedInteractionProgressSystem
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.FeedInteractionProgressSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		System.Int64 local2 = 280
		ulong local3 = 0
		ulong local4 = 0
		System.Int64 local5 = 376
		ulong local6 = 0
		ulong local7 = 0

		System.Boolean local8 = base.HasSingleton<ProjectM.Network.LocalUser>()

		if (local8 != False)
		    ulong local9 = 0

		    Unity.Entities.Entity local10 = .GetSingletonEntity()
		    ulong local11 = 0

		    Unity.Entities.EntityManager local12 = base.EntityManager

		    ProjectM.Controller local13 = .GetComponentData<ProjectM.Controller>()
		    System.Int32 local15 = local13.PreviouslyControlled.Version
		    ulong local16 = 0

		    System.Boolean local17 = .TryGetSyncedEntity(local6) //(Entity& entity)

		    if (local17 == False)
                goto INSN_182B88A23
            endif
		    ulong local18 = 0

		    Unity.Entities.EntityManager local19 = base.EntityManager
		    ulong local20 = 0

		    System.Boolean local21 = .Exists(local6) //(Entity entity)

		    if (local21 == False)
                goto INSN_182B88A23
            endif
		    ProjectM.UI.FeedInteractionProgress local22 = this._FeedInteractionProgress
		    ulong local23 = 0
		    ulong local24 = 0

		    System.Boolean local25 = UnityEngine.Object.op_Equality(local22, local24) //(Object x, Object y)

		    if (local25 != False)
		        ulong local26 = 0

		        Unity.Entities.World local27 = base.World

		        ProjectM.PrefabCollectionSystem local28 = local27.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		        ulong local29 = 0

		        Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription local30 = base.Entities
		        ulong local31 = 0
		        ulong local32 = 0

		        [instruction error - managed method being called is null]
		        ulong local33 = 0

		        base.CompleteDependency()
		        Unity.Entities.EntityQuery local34 = this.<>OnUpdate_LambdaJob0_entityQuery
		        ulong local35 = 0
		        Unity.Profiling.ProfilerMarker local36 = this.<>OnUpdate_LambdaJob0_profilerMarker

		        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()
		        ulong local37 = 0

		        .Execute(this, local34) //(ComponentSystemBase componentSystem, EntityQuery query)
		        System.Int64 local39 = 1
		        ulong local40 = 0

		        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local31) //(IntPtr markerPtr)

		        if (local19 != 0)
                    goto INSN_182B88A3F
                endif

		        if (local39 != 0)
		            System.UInt32 local41 = local39 - 1
		        endif
                
		        ulong local42 = 0

		        [instruction error - managed method being called is null]
		    endif
            
		    ProjectM.UI.FeedInteractionProgress local43 = this._FeedInteractionProgress
		    ulong local44 = 0
		    ulong local45 = 0

		    System.Boolean local46 = UnityEngine.Object.op_Inequality(local43, local45) //(Object x, Object y)

		    if (local46 == False)
                goto INSN_182B88A23
            endif
		    ulong local47 = 0
		    System.Int64 local48 = 264
		    ulong local49 = 0
		    Unity.Collections.NativeList`1<Unity.Entities.Entity> local51 = this._CachedTeamsChecked
		    ulong local52 = 0

		    ProjectM.TeamChecker local53 = ProjectM.TeamChecker.Create()
		    System.Int64 local54 = 2
		    System.Int32 local55 = local53._GetUnitTeam.m_TypeIndex



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.FeedInteractionProgressSystem
	System.Boolean TryGetLocalPlayer(Unity.Entities.Entity& localPlayer, Unity.Entities.Entity& localUser)
		ulong local3 = 0

		System.Boolean boolean = base.HasSingleton<ProjectM.Network.LocalUser>()

		if (boolean != False)

		    Unity.Entities.Entity singletonEntity = .GetSingletonEntity()
		    localUser.Index = singletonEntity

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    ProjectM.Controller componentData = .GetComponentData<ProjectM.Controller>()
		    System.Int32 version = componentData.PreviouslyControlled.Version

		    System.Boolean boolean2 = .TryGetSyncedEntity(localPlayer) //(Entity& entity)

		    if (boolean2 == False)
                goto INSN_182B88B78
            endif

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    System.Boolean boolean3 = .Exists()
		    return boolean3
		endif
        
		ulong local18 = 0

		[instruction error - managed method being called is null]
		ulong local19 = 0
		localUser.Index = boolean

		[instruction error - managed method being called is null]
		localPlayer.Index = boolean

		INSN_182B88B78:
		ulong local20 = 0
		return local20



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.FeedInteractionProgressSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.FeedInteractionProgressSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.UI.UICanvasBase>()
		local5[0] = componentType
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		ulong local8 = 0
		ulong local9 = 0
		ulong local10 = 0
		System.Int32 constant32 = 1
		this.<>OnUpdate_LambdaJob0_entityQuery = constant31

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant32' (constant value of type System.UInt16)}, local8, local10) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr

		Unity.Entities.EntityQuery entityQuery = ProjectM.UI.FeedInteractionProgressSystem.<>GetEntityQuery_ForOnUpdate_LambdaJob1_From()
		this.<>OnUpdate_LambdaJob1_entityQuery = constant35
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local16 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local16, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.FeedInteractionProgressSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		System.Int32 constant41 = 1
		ulong local17 = 0
		ulong local18 = 0

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob1", {'constant41' (constant value of type System.UInt16)}, local17, local18) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob1_profilerMarker = intPtr2
		System.Int32 1 = 1
		Unity.Entities.ComponentType[] local20 = new Unity.Entities.ComponentType[0]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalUser>()
		local20[0] = componentType2

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_LocalUser_28 = constant49
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.FeedInteractionProgressSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.UI.UICanvasBase>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.FeedInteractionProgressSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob1_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[5]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Age>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.LifeTime>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.SpellTarget>()
		local4[3] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Gameplay.Scripting.Script_Siphon_Blood_Buff_DataShared>()
		local4[4] = componentType5
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant37
		return componentSystem
		throw new System.NullReferenceException()


