Type: CharacterCraftingSubMenuMapper


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCraftingSubMenuMapper
	System.Void OnCreate()
		ulong local1 = 0
		System.Int32 4 = 4

		..ctor(256, 4) //(Int32 capacity, Allocator allocator)
		this._UnlockedRecipes = local1

		Unity.Entities.World world = base.World

		ProjectM.GameDataSystem existingSystem = world.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.PrefabCollectionSystem existingSystem2 = world2.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem2

		Unity.Entities.World world3 = base.World

		ProjectM.ProgressionDependencySystem existingSystem3 = world3.GetExistingSystem<ProjectM.ProgressionDependencySystem>()
		this._ProgressionDependencySystem = existingSystem3
		Unity.Entities.ComponentType[] local11 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'CharacterCraftingSubMenu' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local11[0] = componentType

		[instruction error - managed method being called is null]
		this._Query = constant37

		base.RequireForUpdate()

		base.RequireSingletonForUpdate<ProjectM.Network.LocalUser>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCraftingSubMenuMapper
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCraftingSubMenuMapper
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
                goto INSN_180ED9D98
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

		INSN_180ED9D98:
		ulong local19 = 0
		return local19



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCraftingSubMenuMapper
	System.Void OnUpdate()
		ProjectM.UI.CharacterCraftingSubMenuMapper/<>c__DisplayClass10_0 enumeratorInstance = new ProjectM.UI.CharacterCraftingSubMenuMapper/<>c__DisplayClass10_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this
		ulong local5 = 0

		System.Boolean boolean = base.HasSingleton<ProjectM.Network.LocalUser>()

		if (boolean != False)

		    Unity.Entities.Entity singletonEntity = base.GetSingletonEntity<ProjectM.Network.LocalUser>()
		    enumeratorInstance.localUser = singletonEntity

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    ProjectM.Controller componentData = .GetComponentData<ProjectM.Controller>()
		    System.Int32 version = componentData.PreviouslyControlled.Version

		    System.Boolean boolean2 = .TryGetSyncedEntity()

		    if (boolean2 != False)

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager
		        Unity.Entities.Entity localPlayer = enumeratorInstance.localPlayer

		        System.Boolean boolean3 = .Exists(localPlayer) //(Entity entity)

		        if (boolean3 != False)

		            Unity.Entities.EntityManager entityManager3 = base.EntityManager

		            System.Boolean boolean4 = ProjectM.ProgressionUtility.TryGetProgressionEntity()

		            if (boolean4 != False)
		                ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		                Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem._PrefabGuidToEntityMap
		                enumeratorInstance.prefabLookupMap = _PrefabGuidToEntityMap
		                ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem
		                enumeratorInstance.gameDataSystem = _GameDataSystem

		                Unity.Entities.BufferFromEntity`1<ProjectM.RecipeOutputBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.RecipeOutputBuffer>()
		                enumeratorInstance.getOutputItems = constant44
		                  = bufferFromEntity.
		                enumeratorInstance. = 

		                Unity.Entities.EntityQueryBuilder entities = .Entities
		                System.Int32 112 = 112
		                  = entities.
		                  = entities.
		                  = entities.
		                  = entities.

		                ..ctor(enumeratorInstance, {'<OnUpdate>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		                .ForEach<ProjectM.UI.CharacterCraftingSubMenu>()
		            endif
                    
		            return
		        endif
                
		        ulong local43 = 0

		        [instruction error - managed method being called is null]
		        ulong local44 = 0
		        enumeratorInstance.localUser = boolean

		        [instruction error - managed method being called is null]
		        enumeratorInstance.localPlayer = boolean
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCraftingSubMenuMapper
	System.Void .ctor()
		System.Collections.Generic.List`1<WorkstationRecipeGridSelectionEntry/Data> list = new System.Collections.Generic.List`1<WorkstationRecipeGridSelectionEntry/Data>()

		list..ctor()
		this._RecipesDatas = list
		System.Collections.Generic.Dictionary`2<System.Int32,System.Collections.Generic.List`1<CostData>> dictionary = new System.Collections.Generic.Dictionary`2<System.Int32,System.Collections.Generic.List`1<CostData>>()

		dictionary..ctor()
		this._CachedRecipeRequirements = dictionary

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCraftingSubMenuMapper
	System.Void OnCreateForCompiler()

		base..ctor()
		return


