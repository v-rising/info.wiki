Type: GameDataManager


	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataManager
	System.Void OnCreate()
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'PrefabCollectionTag' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local2[0] = componentType
		System.Int32 1 = 1

		Unity.Entities.EntityQueryDesc entityQueryDesc = SystemUtilities.CreateEntityQueryDesc(1, local2) //(EntityQueryOptions options, ComponentType[] componentTypes)

		if (entityQueryDesc != 0)

		    if (entityQueryDesc == 0)
                goto INSN_184B1B2FA
            endif
		endif
        
		local1[0] = entityQueryDesc

		[instruction error - managed method being called is null]
		this._GameDataQuery = constant32
		Unity.Entities.EntityQueryDesc[] local10 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.ComponentType[] local11 = new Unity.Entities.ComponentType[2]

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'RegisterPrefabEvent' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		local11[0] = componentType2

		System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'RegisterPrefab' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle3) //(Type type)
		local11[1] = componentType3
		System.Int32 3 = 3

		Unity.Entities.EntityQueryDesc entityQueryDesc2 = SystemUtilities.CreateEntityQueryDesc(3, local11) //(EntityQueryOptions options, ComponentType[] componentTypes)

		if (entityQueryDesc2 == 0)
            goto INSN_184B1B19F
        endif

		if (entityQueryDesc2 == 0)
            goto INSN_184B1B33A
        endif

		INSN_184B1B19F:
		local10[0] = entityQueryDesc2

		[instruction error - managed method being called is null]
		this._RegisterPrefabQuery = constant50
		Unity.Entities.EntityQueryDesc[] local23 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.ComponentType[] local24 = new Unity.Entities.ComponentType[2]

		System.Type typeFromHandle4 = System.Type.GetTypeFromHandle({'GameDataSubSceneTag' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle4) //(Type type)
		local24[0] = componentType4

		System.Type typeFromHandle5 = System.Type.GetTypeFromHandle({'WaitingForSceneLoad' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle5) //(Type type)
		local24[1] = componentType5
		System.Int32 1 = 1

		Unity.Entities.EntityQueryDesc entityQueryDesc3 = SystemUtilities.CreateEntityQueryDesc(1, local24) //(EntityQueryOptions options, ComponentType[] componentTypes)

		if (entityQueryDesc3 == 0)
            goto INSN_184B1B283
        endif

		if (entityQueryDesc3 == 0)
            goto INSN_184B1B37A
        endif

		INSN_184B1B283:
		local23[0] = entityQueryDesc3

		[instruction error - managed method being called is null]
		Unity.Entities.EntityQuery _GameDataQuery = this._GameDataQuery
		this._LoadingSubSceneQuery = constant68

		base.RequireForUpdate(_GameDataQuery) //(EntityQuery query)
		return
		throw new System.NullReferenceException()

		INSN_184B1B2FA:

		INSN_184B1B33A:

		INSN_184B1B37A:



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataManager
	System.Void OnUpdate()
		ulong local2 = 0

		System.Boolean isEmptyIgnoreFilter = .IsEmptyIgnoreFilter

		if (isEmptyIgnoreFilter == False)

		    System.Boolean isEmptyIgnoreFilter2 = .IsEmptyIgnoreFilter

		    if (isEmptyIgnoreFilter2 != False)
		        System.Int32 3 = 3

		        Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()

		        Unity.Entities.EntityManager entityManager = base.EntityManager
		        System.Int32 1 = 1
		        Unity.Entities.ComponentType[] local12 = new Unity.Entities.ComponentType[0]

		        System.Type typeFromHandle = System.Type.GetTypeFromHandle({'GameDataInitializedSingleton' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		        Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		        local12[0] = componentType

		        Unity.Entities.Entity entity = .CreateEntity(local12) //(ComponentType[] types)

		        System.Int32 int32 = .CalculateEntityCount()

		        ProjectM.WorldTypeSingleton singleton = .GetSingleton<ProjectM.WorldTypeSingleton>()

		        System.String string = System.String.Format("[{0}] GameData Initialized. All {1} GameData Scenes Loaded.", singleton, singleton) //(String format, Object arg0, Object arg1)

		        while (local2 < )

		            Unity.Entities.EntityManager entityManager2 = base.EntityManager

		            Unity.Entities.EntityManager/EntityManagerDebug debug = .Debug

		            System.String entityInfo = debug.GetEntityInfo()

		            System.String string2 = System.String.Format("
                    #{0}: {1}", local25, entityInfo) //(String format, Object arg0, Object arg1)

		            System.String string3 = System.String.Concat(string, string2) //(String str0, String str1)
		            local2 += 1
		        endwhile
                

		        UnityEngine.Debug.Log(string3) //(Object message)
		        this.GameDataInitialized = True
		        ulong local38 = 0

		        base.Enabled = local38
		        throw new System.MissingMethodException()

		        if (local39 != 0)
                    goto INSN_184B1B69E
                endif
		    endif
            
		    return
		    throw new System.IndexOutOfRangeException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_184B1B69E:



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataManager
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataManager
	System.Void OnCreateForCompiler()

		if (constant1 == 0)
		endif
        

		base..ctor()
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.WorldTypeSingleton>()
		local2[0] = componentType

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_WorldTypeSingleton_2 = constant12
		return
		throw new System.NullReferenceException()


