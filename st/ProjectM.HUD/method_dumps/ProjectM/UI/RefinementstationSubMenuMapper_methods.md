Type: RefinementstationSubMenuMapper


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RefinementstationSubMenuMapper
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.GameDataSystem existingSystem = world.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.PrefabCollectionSystem existingSystem2 = world2.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem2
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'RefinementstationSubMenu' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local7[0] = componentType

		[instruction error - managed method being called is null]
		this._Query = constant28
		Unity.Entities.ComponentType[] local13 = new Unity.Entities.ComponentType[2]

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'Controller' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		local13[0] = componentType2

		System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'LocalUser' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle3) //(Type type)
		local13[1] = componentType3

		[instruction error - managed method being called is null]
		Unity.Entities.EntityQuery _Query = this._Query
		this._LocalPlayerQuery = constant37

		base.RequireForUpdate(_Query) //(EntityQuery query)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RefinementstationSubMenuMapper
	System.Boolean TryGetLocalPlayer(Unity.Entities.Entity& localPlayer, Unity.Entities.Entity& localUser)
		ulong local3 = 0

		System.Boolean boolean = base.HasSingleton<ProjectM.Network.LocalUser>()

		if (boolean != False)

		    Unity.Entities.Entity singletonEntity = base.GetSingletonEntity<ProjectM.Network.LocalUser>()
		    localUser.Index = singletonEntity

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    ProjectM.Controller componentData = .GetComponentData<ProjectM.Controller>()
		    System.Int32 version = componentData.PreviouslyControlled.Version

		    System.Boolean boolean2 = .TryGetSyncedEntity(localPlayer) //(Entity& entity)

		    if (boolean2 == False)
                goto INSN_180F12F58
            endif

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    System.Boolean boolean3 = .Exists()
		    return boolean3
		endif
        
		ulong local17 = 0

		[instruction error - managed method being called is null]
		ulong local18 = 0
		localUser.Index = boolean

		[instruction error - managed method being called is null]
		localPlayer.Index = boolean

		INSN_180F12F58:
		ulong local19 = 0
		return local19



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RefinementstationSubMenuMapper
	System.Void OnUpdate()
		ulong local1 = 0
		ProjectM.UI.RefinementstationSubMenuMapper/<>c__DisplayClass11_0 enumeratorInstance = new ProjectM.UI.RefinementstationSubMenuMapper/<>c__DisplayClass11_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this
		ulong local6 = 0

		System.Boolean boolean = base.HasSingleton<ProjectM.Network.LocalUser>()

		if (boolean != False)

		    Unity.Entities.Entity singletonEntity = base.GetSingletonEntity<ProjectM.Network.LocalUser>()
		    ulong local9 = 0

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    ProjectM.Controller componentData = .GetComponentData<ProjectM.Controller>(local9) //(Entity entity)
		    System.Int32 version = componentData.PreviouslyControlled.Version

		    System.Boolean boolean2 = .TryGetSyncedEntity(local9) //(Entity& entity)

		    if (boolean2 != False)
		        ulong local16 = 0

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager

		        System.Boolean boolean3 = this.Exists(local16) //(Entity entity)

		        if (boolean3 != False)

		            Unity.Entities.BufferFromEntity`1<ProjectM.RecipeRequirementBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.RecipeRequirementBuffer>()
		            enumeratorInstance.getRequirements = constant29
		              = bufferFromEntity.
		            enumeratorInstance. = 

		            Unity.Entities.BufferFromEntity`1<ProjectM.RecipeOutputBuffer> bufferFromEntity2 = .GetBufferFromEntity<ProjectM.RecipeOutputBuffer>()
		            enumeratorInstance.getOutputItems = constant31
		              = bufferFromEntity2.
		            enumeratorInstance. = 

		            Unity.Entities.EntityQueryBuilder entities = .Entities
		            System.Int32 112 = 112
		              = entities.
		              = entities.
		              = entities.
		              = entities.

		            ..ctor(enumeratorInstance, {'<OnUpdate>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		            .ForEach<ProjectM.UI.RefinementstationSubMenu>()
		        endif
                
		        return
		    endif
            
		    ulong local36 = 0

		    [instruction error - managed method being called is null]
		    ulong local37 = 0

		    [instruction error - managed method being called is null]
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RefinementstationSubMenuMapper
	System.Void .ctor()
		System.Collections.Generic.List`1<ProjectM.UI.StationBonusEntry/Data> list = new System.Collections.Generic.List`1<ProjectM.UI.StationBonusEntry/Data>()

		list..ctor()
		this._BonusDatas = list
		System.Collections.Generic.List`1<RefinementstationRecipeEntry/Data> list2 = new System.Collections.Generic.List`1<RefinementstationRecipeEntry/Data>()

		list2..ctor()
		this._RecipesDatas = list2
		System.Collections.Generic.List`1<ItemGridSelectionEntry/Data> list3 = new System.Collections.Generic.List`1<ItemGridSelectionEntry/Data>()

		list3..ctor()
		this._InputDatas = list3
		System.Collections.Generic.List`1<ItemGridSelectionEntry/Data> list4 = new System.Collections.Generic.List`1<ItemGridSelectionEntry/Data>()

		list4..ctor()
		this._OutputDatas = list4

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RefinementstationSubMenuMapper
	System.Void OnCreateForCompiler()

		base..ctor()
		return


