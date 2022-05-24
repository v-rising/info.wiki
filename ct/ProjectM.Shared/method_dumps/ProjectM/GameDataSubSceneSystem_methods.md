Type: GameDataSubSceneSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSubSceneSystem
	System.Void LoadGameDataSubSceneAsync(Unity.Scenes.SubScene subScene, ProjectM.LoadToTargetWorld loadToTargetWorld, Unity.Scenes.SceneSystem/LoadParameters loadParameters)
		ulong local4 = 0
		ulong local5 = 0
		Unity.Entities.Hash128 _SceneGUID = subScene._SceneGUID

		System.String string = .ToString()
		ProjectM.SceneLoadSystem _SceneLoadSystem = this._SceneLoadSystem

		Unity.Entities.Entity entity = _SceneLoadSystem.LoadSceneAsync(subScene, string, True, loadToTargetWorld, loadParameters) //(SubScene subScene, String tag, Boolean waitForSceneLoad, LoadToTargetWorld loadToTargetWorld, LoadParameters loadParameters)

		System.String string2 = .ToString()

		System.String string3 = System.String.Concat("Loading GameData SubScene ", string, ", GameData Scene Entity: ", string2) //(String str0, String str1, String str2, String str3)

		UnityEngine.Debug.Log(string3) //(Object message)

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = .AddComponent<ProjectM.GameDataSubSceneTag>(entity) //(Entity entity)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSubSceneSystem
	System.Boolean IsLoading()

		System.Boolean isEmptyIgnoreFilter = .IsEmptyIgnoreFilter
		System.Boolean local3 = isEmptyIgnoreFilter == False
		return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSubSceneSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.SceneLoadSystem existingSystem = world.GetExistingSystem<ProjectM.SceneLoadSystem>()
		this._SceneLoadSystem = existingSystem
		Unity.Entities.EntityQuery _MainQuery = this._MainQuery

		base.RequireForUpdate(_MainQuery) //(EntityQuery query)

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.EntityQueryDesc[] local9 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.ComponentType[] local10 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'SceneTag' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local10[0] = componentType
		System.Int32 3 = 3

		Unity.Entities.EntityQueryDesc entityQueryDesc = SystemUtilities.CreateEntityQueryDesc(3, local10) //(EntityQueryOptions options, ComponentType[] componentTypes)

		if (entityQueryDesc != 0)

		    if (entityQueryDesc == 0)
                goto INSN_1829D988B
            endif
		endif
        
		local9[0] = entityQueryDesc

		Unity.Entities.EntityQuery entityQuery = .CreateEntityQuery()
		this._SceneTagQuery = constant34

		Unity.Entities.EntityManager entityManager2 = base.EntityManager
		Unity.Entities.EntityQueryDesc[] local21 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.ComponentType[] local22 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'SceneSection' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		local22[0] = componentType2
		System.Int32 3 = 3

		Unity.Entities.EntityQueryDesc entityQueryDesc2 = SystemUtilities.CreateEntityQueryDesc(3, local22) //(EntityQueryOptions options, ComponentType[] componentTypes)

		if (entityQueryDesc2 == 0)
            goto INSN_1829D9736
        endif

		if (entityQueryDesc2 == 0)
            goto INSN_1829D98BB
        endif

		INSN_1829D9736:
		local21[0] = entityQueryDesc2

		Unity.Entities.EntityQuery entityQuery2 = .CreateEntityQuery()
		this._SceneSectionQuery = constant51

		Unity.Entities.EntityManager entityManager3 = base.EntityManager
		Unity.Entities.EntityQueryDesc[] local33 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.ComponentType[] local34 = new Unity.Entities.ComponentType[2]

		System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'SceneTag' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle3) //(Type type)
		local34[0] = componentType3

		System.Type typeFromHandle4 = System.Type.GetTypeFromHandle({'SceneSection' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle4) //(Type type)
		local34[1] = componentType4
		System.Int32 3 = 3

		Unity.Entities.EntityQueryDesc entityQueryDesc3 = SystemUtilities.CreateEntityQueryDesc(3, local34) //(EntityQueryOptions options, ComponentType[] componentTypes)

		if (entityQueryDesc3 == 0)
            goto INSN_1829D982B
        endif

		if (entityQueryDesc3 == 0)
            goto INSN_1829D98FB
        endif

		INSN_1829D982B:
		local33[0] = entityQueryDesc3

		Unity.Entities.EntityQuery entityQuery3 = .CreateEntityQuery()
		this._SceneTagWithSectionQuery = constant73
		return
		throw new System.NullReferenceException()

		INSN_1829D988B:

		INSN_1829D98BB:

		INSN_1829D98FB:



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSubSceneSystem
	System.Void OnDestroy()

		.Dispose()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSubSceneSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		ulong local3 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local6 = 0

		[instruction error - managed method being called is null]

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>RemoveSceneTagOnGameDataSceneLoad_entityQuery = this.<>RemoveSceneTagOnGameDataSceneLoad_entityQuery
		Unity.Profiling.ProfilerMarker <>RemoveSceneTagOnGameDataSceneLoad_profilerMarker = this.<>RemoveSceneTagOnGameDataSceneLoad_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		.Execute(this, <>RemoveSceneTagOnGameDataSceneLoad_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)
		ulong local13 = 0

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local6) //(IntPtr markerPtr)

		if (constant26 == 0)

		    [instruction error - managed method being called is null]

		    System.Int32 length = .Length

		    if (length > 0)

		        Unity.Entities.Entity item = .Item

		        Unity.Entities.Entity item2 = .Item

		        Unity.Entities.EntityManager entityManager = .EntityManager

		        Unity.Entities.Entity item3 = .Item

		        System.Boolean boolean = .HasComponent<Unity.Entities.SceneSectionData>(item3) //(Entity entity)

		        if (boolean != False)

		            Unity.Entities.EntityManager entityManager2 = .EntityManager

		            Unity.Entities.Entity item4 = .Item

		            Unity.Entities.SceneSectionData componentData = .GetComponentData<Unity.Entities.SceneSectionData>()
		            System.Int32 subSectionIndex = componentData.SubSectionIndex

		            .SetSharedComponentFilter<Unity.Entities.SceneTag, Unity.Entities.SceneSection>()

		            Unity.Entities.EntityManager entityManager3 = .EntityManager

		            System.Type typeFromHandle = System.Type.GetTypeFromHandle({'SceneTag' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		            Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)

		            System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'SceneSection' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		            Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		            ulong local39 = 0

		            ..ctor(componentType, componentType2) //(ComponentType a, ComponentType b)

		            .RemoveComponent(<>RemoveSceneTagOnGameDataSceneLoad_entityQuery, local39) //(EntityQuery entityQuery, ComponentTypes types)

		            .SetSharedComponentFilter<Unity.Entities.SceneSection>()

		            Unity.Entities.EntityManager entityManager4 = .EntityManager

		            .RemoveComponent<Unity.Entities.SceneSection>(local39) //(EntityQuery entityQuery)
		        endif
                

		        .SetSharedComponentFilter<Unity.Entities.SceneTag>()

		        Unity.Entities.EntityManager entityManager5 = .EntityManager

		        .RemoveComponent<Unity.Entities.SceneTag>(local3) //(EntityQuery entityQuery)
		        local13 += 1

		        System.Int32 length2 = .Length
		    endif
            

		    .Dispose()
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSubSceneSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSubSceneSystem
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.GameDataSubSceneSystem.<>GetEntityQuery_ForRemoveSceneTagOnGameDataSceneLoad_From()
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 constant6 = 1
		this.<>RemoveSceneTagOnGameDataSceneLoad_entityQuery = constant5
		this._MainQuery = constant7

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("RemoveSceneTagOnGameDataSceneLoad", {'constant6' (constant value of type System.UInt16)}, local4, local5) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>RemoveSceneTagOnGameDataSceneLoad_profilerMarker = intPtr
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSubSceneSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForRemoveSceneTagOnGameDataSceneLoad_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.GameDataSubSceneTag>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Scenes.ResolvedSectionEntity>()
		local4[1] = componentType2
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.WaitingForSceneLoad>()
		local7[0] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.GameDataSubSceneSystem/HasRemovedSceneTags>()
		local7[1] = componentType4
		entityQueryDesc.None = local7

		[instruction error - managed method being called is null]
		componentSystem. = constant38
		return componentSystem
		throw new System.NullReferenceException()


