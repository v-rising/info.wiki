Type: DangerTextParentSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DangerTextParentSystem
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

	Declaring Type: ProjectM.UI.DangerTextParentSystem
	System.Void OnDestroy()
		ProjectM.UI.DangerTextParent _DangerTextParent = this._DangerTextParent
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_DangerTextParent, local3) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UI.DangerTextParent _DangerTextParent2 = this._DangerTextParent

		    UnityEngine.GameObject gameObject = _DangerTextParent2.gameObject

		    UnityEngine.Object.Destroy(gameObject) //(Object obj)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DangerTextParentSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		System.Int32 104 = 104
		System.Int32 80 = 80
		ulong local5 = 0
		ulong local6 = 0

		System.Boolean boolean = base.HasSingleton<ProjectM.Network.LocalUser>()

		if (boolean != False)

		    Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    ProjectM.Controller componentData = .GetComponentData<ProjectM.Controller>()
		    System.Int32 version = componentData.PreviouslyControlled.Version

		    System.Boolean boolean2 = .TryGetSyncedEntity(local5) //(Entity& entity)

		    if (boolean2 == False)
                goto INSN_182D95CC9
            endif

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    System.Boolean boolean3 = .Exists(local5) //(Entity entity)

		    if (boolean3 == False)
                goto INSN_182D95CC9
            endif

		    Unity.Entities.World world = base.World

		    ProjectM.PrefabCollectionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		    ProjectM.UI.DangerTextParent _DangerTextParent = this._DangerTextParent
		    ulong local26 = 0

		    System.Boolean boolean4 = UnityEngine.Object.op_Equality(_DangerTextParent, local26) //(Object x, Object y)

		    if (boolean4 != False)

		        Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		        ulong local30 = 0

		        [instruction error - managed method being called is null]

		        base.CompleteDependency()
		        Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		        Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		        .Execute(this, <>OnUpdate_LambdaJob0_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)
		        System.Int64 local38 = 1

		        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local30) //(IntPtr markerPtr)

		        if (entityManager2 != 0)
                    goto INSN_182D95CE5
                endif

		        if (local38 != 0)
		            System.UInt32 local40 = local38 - 1
		        endif
                

		        [instruction error - managed method being called is null]
		    endif
            
		    ProjectM.UI.DangerTextParent _DangerTextParent2 = this._DangerTextParent
		    ulong local44 = 0

		    System.Boolean boolean5 = UnityEngine.Object.op_Inequality(_DangerTextParent2, local44) //(Object x, Object y)

		    if (boolean5 == False)
                goto INSN_182D95CC9
            endif
		    ProjectM.UI.DangerTextParent _DangerTextParent3 = this._DangerTextParent
		    ProjectM.PrefabGuidComponent prefab_NoBlood = _DangerTextParent3.Prefab_NoBlood

		    System.Int32 guidHash = prefab_NoBlood.GuidHash
		    ProjectM.UI.DangerTextParent _DangerTextParent4 = this._DangerTextParent
		    ProjectM.PrefabGuidComponent prefab_HolyArea = _DangerTextParent4.Prefab_HolyArea

		    System.Int32 guidHash2 = prefab_HolyArea.GuidHash
		    ProjectM.UI.DangerTextParent _DangerTextParent5 = this._DangerTextParent
		    ProjectM.PrefabGuidComponent prefab_HeavyHolyArea = _DangerTextParent5.Prefab_HeavyHolyArea

		    System.Int32 guidHash3 = prefab_HeavyHolyArea.GuidHash
		    ProjectM.UI.DangerTextParent _DangerTextParent6 = this._DangerTextParent
		    ProjectM.PrefabGuidComponent prefab_Silver = _DangerTextParent6.Prefab_Silver

		    System.Int32 guidHash4 = prefab_Silver.GuidHash
		    ProjectM.UI.DangerTextParent _DangerTextParent7 = this._DangerTextParent
		    ProjectM.PrefabGuidComponent prefab_GarlicArea = _DangerTextParent7.Prefab_GarlicArea

		    System.Int32 guidHash5 = prefab_GarlicArea.GuidHash

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities2 = base.Entities
		    System.Int32 104 = 104

		    .ScheduleTimeInitialize()

		    base.CompleteDependency()
		    Unity.Entities.EntityQuery <>OnUpdate_LambdaJob1_entityQuery = this.<>OnUpdate_LambdaJob1_entityQuery
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.DangerTextParentSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst
		    Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob1_profilerMarker = this.<>OnUpdate_LambdaJob1_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.DangerTextParentSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1>()
		    local5 += 1

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (entityManager2 != 0)
                goto INSN_182D95CF0
            endif

		    if (local5 == 0)
                goto INSN_182D95AEF
            endif
		    System.Int32 -1 = 4294967295

		    INSN_182D95AEF:

		    .WriteToDisplayClass()

		    if ( != 0)
                goto INSN_182D95BD7
            endif

		    [instruction error - managed method being called is null]
		    System.Int32 80 = 80

		    .ScheduleTimeInitialize()

		    .CompleteDependency()
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.UI.DangerTextParentSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.DangerTextParentSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob2>()

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (entityManager2 != 0)
                goto INSN_182D95CFB
            endif

		    .WriteToDisplayClass()

		    INSN_182D95BD7:

		    if (local49 != 0)
                goto INSN_182D95BFB
            endif
		    local49. = 0

		    INSN_182D95BFB:

		    if (local49 > 5)
                goto INSN_182D95CC9
            endif
		     += constant98

		    .Set()
		endif
        
		ulong local93 = 0

		[instruction error - managed method being called is null]
		ulong local94 = 0

		[instruction error - managed method being called is null]

		INSN_182D95CC9:
		return

		INSN_182D95CE5:

		INSN_182D95CF0:

		INSN_182D95CFB:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DangerTextParentSystem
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
                goto INSN_182D95E98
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

		INSN_182D95E98:
		ulong local20 = 0
		return local20



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DangerTextParentSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DangerTextParentSystem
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
		System.Int32 constant35 = 1
		this.<>OnUpdate_LambdaJob0_entityQuery = constant34

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant35' (constant value of type System.UInt16)}, local8, local9) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr

		Unity.Entities.EntityQuery entityQuery = ProjectM.UI.DangerTextParentSystem.<>GetEntityQuery_ForOnUpdate_LambdaJob1_From()
		this.<>OnUpdate_LambdaJob1_entityQuery = constant38
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local15 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local15, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.DangerTextParentSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local16 = 0
		ulong local17 = 0
		System.Int32 constant44 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob1", {'constant44' (constant value of type System.UInt16)}, local16, local17) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob1_profilerMarker = intPtr2
		Unity.Entities.EntityQueryDesc[] local19 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local19[0] = entityQueryDesc2
		Unity.Entities.ComponentType[] local22 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Buff>()
		local22[0] = componentType2
		entityQueryDesc2.All = local22

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob2_entityQuery = constant65
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local27 = 0

		jobChunkRunWithoutJobSystemDelegate2..ctor(local27, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.DangerTextParentSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local28 = 0
		ulong local29 = 0
		System.Int32 constant71 = 1

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob2", {'constant71' (constant value of type System.UInt16)}, local28, local29) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob2_profilerMarker = intPtr3
		Unity.Entities.ComponentType[] local31 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalUser>()
		local31[0] = componentType3

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_LocalUser_24 = constant81
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DangerTextParentSystem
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

	Declaring Type: ProjectM.UI.DangerTextParentSystem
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



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DangerTextParentSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob2_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Buff>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()


