Type: UnitSpawnerstationSubMenuMapper


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UnitSpawnerstationSubMenuMapper
	System.Void OnStartRunning()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UnitSpawnerstationSubMenuMapper
	System.Void OnStopRunning()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UnitSpawnerstationSubMenuMapper
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.GameDataSystem existingSystem = world.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.PrefabCollectionSystem existingSystem2 = world2.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem2
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'UnitSpawnerstationSubMenu' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local7[0] = componentType

		[instruction error - managed method being called is null]
		this._Query = constant27

		base.RequireForUpdate()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UnitSpawnerstationSubMenuMapper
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
                goto INSN_180FD2408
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

		INSN_180FD2408:
		ulong local19 = 0
		return local19



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UnitSpawnerstationSubMenuMapper
	System.Void OnUpdate()
		ulong local1 = 0
		ulong local2 = 0
		ProjectM.UI.UnitSpawnerstationSubMenuMapper/<>c__DisplayClass12_0 enumeratorInstance = new ProjectM.UI.UnitSpawnerstationSubMenuMapper/<>c__DisplayClass12_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this
		ulong local7 = 0

		System.Boolean boolean = base.HasSingleton<ProjectM.Network.LocalUser>()

		if (boolean != False)

		    Unity.Entities.Entity singletonEntity = base.GetSingletonEntity<ProjectM.Network.LocalUser>()
		    ulong local10 = 0

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    ProjectM.Controller componentData = .GetComponentData<ProjectM.Controller>(local10) //(Entity entity)
		    System.Int32 version = componentData.PreviouslyControlled.Version

		    System.Boolean boolean2 = .TryGetSyncedEntity(local10) //(Entity& entity)

		    if (boolean2 != False)
		        ulong local17 = 0

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager

		        System.Boolean boolean3 = this.Exists(local17) //(Entity entity)

		        if (boolean3 != False)
		            ulong local21 = 0

		            Unity.Entities.EntityManager entityManager3 = base.EntityManager

		            System.Boolean boolean4 = ProjectM.InventoryUtilities.TryGetInventory(entityManager3, local21, local1) //(EntityManager entityManager, Entity entity, NativeArray`1& inventory)

		            if (boolean4 != False)

		                Unity.Entities.World world = base.World

		                ProjectM.GameDataSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.GameDataSystem>()
		                enumeratorInstance.gameDataSystem = orCreateSystem

		                Unity.Entities.BufferFromEntity`1<ProjectM.RecipeRequirementBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.RecipeRequirementBuffer>()
		                enumeratorInstance.getRequirements = constant36
		                  = bufferFromEntity.
		                enumeratorInstance. = 

		                Unity.Entities.BufferFromEntity`1<ProjectM.RecipeOutputBuffer> bufferFromEntity2 = .GetBufferFromEntity<ProjectM.RecipeOutputBuffer>()
		                enumeratorInstance.getOutputItems = constant38
		                  = bufferFromEntity2.
		                enumeratorInstance. = 

		                Unity.Entities.EntityQueryBuilder entities = .Entities
		                System.Int32 112 = 112
		                  = entities.
		                  = entities.
		                  = entities.
		                  = entities.

		                ..ctor(enumeratorInstance, {'<OnUpdate>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		                .ForEach<ProjectM.UI.UnitSpawnerstationSubMenu>()
		                throw new System.MissingMethodException()
		            endif
                    
		            return
		        endif
                
		        ulong local45 = 0

		        [instruction error - managed method being called is null]
		        ulong local46 = 0

		        [instruction error - managed method being called is null]
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UnitSpawnerstationSubMenuMapper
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

	Declaring Type: ProjectM.UI.UnitSpawnerstationSubMenuMapper
	System.Void OnCreateForCompiler()

		this.OnStartRunning()
		return


