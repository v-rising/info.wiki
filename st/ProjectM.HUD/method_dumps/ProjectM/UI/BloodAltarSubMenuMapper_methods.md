Type: BloodAltarSubMenuMapper


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BloodAltarSubMenuMapper
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.GameDataSystem existingSystem = world.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.PrefabCollectionSystem existingSystem2 = world2.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem2
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'BloodAltarSubMenu' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local7[0] = componentType

		[instruction error - managed method being called is null]
		this._Query = constant33
		Unity.Entities.ComponentType[] local13 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local13[0] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Script_BloodAltar_TrackVBloodUnit_Shared>()
		local13[1] = componentType3

		[instruction error - managed method being called is null]
		this._BuffQuery = constant42
		Unity.Entities.EntityQueryDesc[] local17 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		Unity.Entities.ComponentType[] local20 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.VBloodConsumeSource>()
		local20[0] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.Prefab>()
		local20[1] = componentType5
		entityQueryDesc.All = local20
		entityQueryDesc.Options = 1

		if (componentType5 != 0)
		    local17[0] = entityQueryDesc

		    [instruction error - managed method being called is null]
		    Unity.Entities.EntityQuery _Query = this._Query
		    this._VBloodUnitsQuery = constant61

		    base.RequireForUpdate(_Query) //(EntityQuery query)

		    base.RequireSingletonForUpdate<ProjectM.Network.LocalUser>()
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BloodAltarSubMenuMapper
	System.Void OnDestroy()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BloodAltarSubMenuMapper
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
                goto INSN_18073361B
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

		INSN_18073361B:
		ulong local20 = 0
		return local20



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BloodAltarSubMenuMapper
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		ulong local5 = 0
		System.Int32 88 = 88
		ulong local9 = 0

		System.Boolean boolean = base.HasSingleton<ProjectM.Network.LocalUser>()

		if (boolean != False)

		    Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    ProjectM.Controller componentData = .GetComponentData<ProjectM.Controller>()
		    System.Int32 version = componentData.PreviouslyControlled.Version

		    System.Boolean boolean2 = .TryGetSyncedEntity(local1) //(Entity& entity)

		    if (boolean2 == False)
                goto INSN_1807334BE
            endif

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    System.Boolean boolean3 = .Exists(local1) //(Entity entity)

		    if (boolean3 == False)
                goto INSN_1807334BE
            endif

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager

		    System.Boolean boolean4 = ProjectM.ProgressionUtility.TryGetProgressionEntity(entityManager3, singletonEntity, local1) //(EntityManager entityManager, Entity user, Entity& progressionEntity)

		    if (boolean4 == False)
                goto INSN_1807334BE
            endif
		    ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		    Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem._PrefabGuidToEntityMap
		    ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem

		    Unity.Collections.NativeArray`1<ProjectM.Buff> nativeArray = .ToComponentDataArray<ProjectM.Buff>()

		    Unity.Collections.NativeArray`1<ProjectM.Script_BloodAltar_TrackVBloodUnit_Shared> nativeArray2 = .ToComponentDataArray<ProjectM.Script_BloodAltar_TrackVBloodUnit_Shared>()
		    ulong local37 = 0

		    while (local1 < )
		        System.Int32 0 = 0

		        [instruction error - managed method being called is null]

		        if (local33 == 0)
		            local1 += 1
		        endwhile
                
		        goto INSN_1807332A4
                
		        local1 += local1

		        INSN_1807332A4:
		        ulong local40 = 0

		        Unity.Entities.EntityManager entityManager4 = base.EntityManager

		        System.Boolean boolean5 = EntityManagerExtensions.TryGetComponentData<ProjectM.Equipment>()

		        if (boolean5 == False)
                    goto INSN_1807332F5
                endif

		        System.Single fullLevel = .GetFullLevel()

		        INSN_1807332F5:
		        System.Int32 3 = 3

		        Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray3 = .ToEntityArray()

		        Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		        System.Int32 88 = 88

		        .ScheduleTimeInitialize()

		        base.CompleteDependency()
		        Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		        Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		        .Execute(this, <>OnUpdate_LambdaJob0_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)
		        local1 += 1

		        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		        if (entityManager2 != 0)
                    goto INSN_1807334DA
                endif

		        if (local1 == 0)
                    goto INSN_1807333E1
                endif
		        System.Int32 -1 = 4294967295

		        INSN_1807333E1:

		        .WriteToDisplayClass()
		        local60 += 1
		        throw new System.MissingMethodException()

		        if (entityManager2 != 0)
                    goto INSN_1807334E5
                endif

		        if (local60 == 0)
                    goto INSN_18073344C
                endif
		        System.Int32 local64 = local60 - 1

		        if ( != 536)
                    goto INSN_18073344C
                endif

		        INSN_18073344C:
		        throw new System.MissingMethodException()

		        if (entityManager2 != 0)
                    goto INSN_1807334F0
                endif

		        if (local60 == 0)
                    goto INSN_180733489
                endif
		        System.Int32 local66 = local60 - 1

		        if ( != 536)
                    goto INSN_180733489
                endif

		        INSN_180733489:
		        throw new System.MissingMethodException()

		        if (entityManager2 != 0)
                    goto INSN_1807334FB
                endif
		    else
		        ulong local68 = 0

		        [instruction error - managed method being called is null]
		        ulong local69 = 0

		        [instruction error - managed method being called is null]
		    endif
            
		    return

		    INSN_1807334DA:

		    INSN_1807334E5:

		    INSN_1807334F0:

		    INSN_1807334FB:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BloodAltarSubMenuMapper
	System.Boolean AlreadyAdded(System.Collections.Generic.List`1<ResearchEntry/Data> unlockData, ProjectM.PrefabGUID guid)
		System.Int32 local4 = guid.GuidHash
		ulong local6 = 0
		ulong local7 = 0

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()
		T current = enumerator.current
		  = enumerator.
		  = enumerator.
		  = enumerator.
		  = enumerator.
		  = enumerator.
		  = enumerator.

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    [instruction error - managed method being called is null]

		    if (boolean != False)
		        local7 += 1
		    else
		        local7 += 1
		    endif
            

		    .Dispose()

		    if (constant18 != 0)
                goto INSN_180732981
            endif

		    if (local7 == 0)
                goto INSN_180732977
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 60)
                goto INSN_180732977
            endif
		    return local6

		    INSN_180732977:
		    throw new System.NullReferenceException()

		    INSN_180732981:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BloodAltarSubMenuMapper
	System.Void .ctor()
		System.Collections.Generic.List`1<BloodAltarHuntEntry/Data> list = new System.Collections.Generic.List`1<BloodAltarHuntEntry/Data>()

		list..ctor()
		this._HuntData = list
		System.Collections.Generic.List`1<ResearchEntry/Data> list2 = new System.Collections.Generic.List`1<ResearchEntry/Data>()

		list2..ctor()
		this._UnlockPowersData = list2
		System.Collections.Generic.List`1<ResearchEntry/Data> list3 = new System.Collections.Generic.List`1<ResearchEntry/Data>()

		list3..ctor()
		this._UnlockStructuresData = list3
		System.Collections.Generic.List`1<ResearchEntry/Data> list4 = new System.Collections.Generic.List`1<ResearchEntry/Data>()

		list4..ctor()
		this._UnlockRecipesData = list4

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BloodAltarSubMenuMapper
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.BloodAltarSubMenu>()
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
		this._SingletonEntityQuery_LocalUser_9 = constant39
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BloodAltarSubMenuMapper
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.BloodAltarSubMenu>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()


