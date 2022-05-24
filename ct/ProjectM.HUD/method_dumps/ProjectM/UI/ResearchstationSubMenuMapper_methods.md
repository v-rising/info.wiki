Type: ResearchstationSubMenuMapper


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ResearchstationSubMenuMapper
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.GameDataSystem existingSystem = world.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.PrefabCollectionSystem existingSystem2 = world2.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem2
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'ResearchstationSubMenu' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local7[0] = componentType

		[instruction error - managed method being called is null]
		this._Query = constant28

		base.RequireForUpdate()

		base.RequireSingletonForUpdate<ProjectM.Network.LocalUser>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ResearchstationSubMenuMapper
	System.Void OnDestroy()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ResearchstationSubMenuMapper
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
                goto INSN_182744B48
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

		INSN_182744B48:
		ulong local20 = 0
		return local20



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ResearchstationSubMenuMapper
	System.Void OnUpdate()
		System.Int32 88 = 88
		ulong local3 = 0
		ulong local6 = 0

		System.Boolean boolean = base.HasSingleton<ProjectM.Network.LocalUser>()

		if (boolean != False)

		    Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    ProjectM.Controller componentData = .GetComponentData<ProjectM.Controller>()
		    System.Int32 version = componentData.PreviouslyControlled.Version

		    System.Boolean boolean2 = .TryGetSyncedEntity(local3) //(Entity& entity)

		    if (boolean2 == False)
                goto INSN_182744A0C
            endif

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    System.Boolean boolean3 = .Exists(local3) //(Entity entity)

		    if (boolean3 == False)
                goto INSN_182744A0C
            endif

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager

		    System.Boolean boolean4 = ProjectM.ProgressionUtility.TryGetProgressionEntity()

		    if (boolean4 == False)
                goto INSN_182744A0C
            endif
		    ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		    Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem._PrefabGuidToEntityMap
		    ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem

		    Unity.Entities.BufferFromEntity`1<ProjectM.RecipeOutputBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.RecipeOutputBuffer>()

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		    System.Int32 88 = 88

		    .ScheduleTimeInitialize()

		    base.CompleteDependency()
		    Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		    Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    .Execute(this, <>OnUpdate_LambdaJob0_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (entityManager2 != 0)
                goto INSN_182744A28
            endif

		    .WriteToDisplayClass()
		else
		    ulong local40 = 0

		    [instruction error - managed method being called is null]
		    ulong local41 = 0

		    [instruction error - managed method being called is null]
		endif
        
		return

		INSN_182744A28:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ResearchstationSubMenuMapper
	System.Boolean AffordToUnlock(System.Collections.Generic.List`1<CostData> researchCost)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		ulong local4 = 0

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()
		T current = enumerator.current
		  = enumerator.

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    if ( == 0)
		        ulong local10 = 0
		        local4 += 1
		    else
		        local4 += 1
		    endif
            

		    .Dispose()

		    if (constant15 != 0)
                goto INSN_1827443A3
            endif

		    if (local4 == 0)
                goto INSN_182744399
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 54)
                goto INSN_182744399
            endif
		    return local3

		    INSN_182744399:
		    throw new System.NullReferenceException()

		    INSN_1827443A3:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ResearchstationSubMenuMapper
	System.Void .ctor()
		System.Collections.Generic.List`1<ProjectM.UI.StationBonusEntry/Data> list = new System.Collections.Generic.List`1<ProjectM.UI.StationBonusEntry/Data>()

		list..ctor()
		this._BonusDatas = list
		System.Collections.Generic.Dictionary`2<ProjectM.TechCateogry,System.Collections.Generic.List`1<ResearchEntry/Data>> dictionary = new System.Collections.Generic.Dictionary`2<ProjectM.TechCateogry,System.Collections.Generic.List`1<ResearchEntry/Data>>()

		dictionary..ctor()
		this._ResearchDatas = dictionary
		System.Collections.Generic.Dictionary`2<System.Int32,System.Collections.Generic.List`1<CostData>> dictionary2 = new System.Collections.Generic.Dictionary`2<System.Int32,System.Collections.Generic.List`1<CostData>>()

		dictionary2..ctor()
		this._CachedResearchCosts = dictionary2

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ResearchstationSubMenuMapper
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.ResearchstationSubMenu>()
		local5[0] = componentType
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		ulong local8 = 0
		ulong local9 = 0
		System.Int32 constant28 = 1
		this.<>OnUpdate_LambdaJob0_entityQuery = constant27

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant28' (constant value of type System.UInt16)}, local8, local9) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		Unity.Entities.ComponentType[] local11 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalUser>()
		local11[0] = componentType2

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_LocalUser_18 = constant39
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ResearchstationSubMenuMapper
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.ResearchstationSubMenu>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()


