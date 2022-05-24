Type: PrisonSubMenuMapper


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PrisonSubMenuMapper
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

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'PrisonSubMenu' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local11[0] = componentType

		[instruction error - managed method being called is null]
		this._Query = constant38
		Unity.Entities.ComponentType[] local17 = new Unity.Entities.ComponentType[2]

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'Controller' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		local17[0] = componentType2

		System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'LocalUser' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle3) //(Type type)
		local17[1] = componentType3

		[instruction error - managed method being called is null]
		Unity.Entities.EntityQuery _Query = this._Query
		this._LocalPlayerQuery = constant47

		base.RequireForUpdate(_Query) //(EntityQuery query)

		base.RequireSingletonForUpdate<ProjectM.Network.LocalUser>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PrisonSubMenuMapper
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PrisonSubMenuMapper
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
                goto INSN_182788BF8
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

		INSN_182788BF8:
		ulong local19 = 0
		return local19



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PrisonSubMenuMapper
	System.Void OnUpdate()
		ProjectM.UI.PrisonSubMenuMapper/<>c__DisplayClass14_0 enumeratorInstance = new ProjectM.UI.PrisonSubMenuMapper/<>c__DisplayClass14_0()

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

		                Unity.Entities.EntityQueryBuilder entities = .Entities
		                System.Int32 112 = 112
		                  = entities.
		                  = entities.
		                  = entities.
		                  = entities.

		                ..ctor(enumeratorInstance, {'<OnUpdate>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		                .ForEach<ProjectM.UI.PrisonSubMenu>()
		            endif
                    
		            return
		        endif
                
		        ulong local41 = 0

		        [instruction error - managed method being called is null]
		        ulong local42 = 0
		        enumeratorInstance.localUser = boolean

		        [instruction error - managed method being called is null]
		        enumeratorInstance.localPlayer = boolean
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PrisonSubMenuMapper
	System.Void UpdateHealth(ProjectM.UI.PrisonSubMenu menu, Unity.Entities.Entity prisoner)

		Unity.Core.TimeData time = base.Time

		Unity.Entities.EntityManager entityManager = base.EntityManager

		ProjectM.Health componentData = .GetComponentData<ProjectM.Health>()
		ProjectM.ModifiableFloat maxHealth = componentData.MaxHealth

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		ProjectM.UI.HealthBarHUD componentData2 = .GetComponentData<ProjectM.UI.HealthBarHUD>()

		[instruction error - managed method being called is null]
		UnityEngine.UI.Image image_Prisoner_Health = menu.Image_Prisoner_Health

		StunShared.UI.UIHelper.SetFillAmount()
		UnityEngine.UI.Image image_Prisoner_Shield = menu.Image_Prisoner_Shield
		ulong local20 = 0

		StunShared.UI.UIHelper.SetFillAmount(image_Prisoner_Shield, local20) //(Image image, Single fillAmount)
		UnityEngine.UI.Image image_Prisoner_RecentDamage = menu.Image_Prisoner_RecentDamage

		StunShared.UI.UIHelper.SetFillAmount()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PrisonSubMenuMapper
	System.Void .ctor()
		System.Collections.Generic.List`1<ProjectM.UI.StationBonusEntry/Data> list = new System.Collections.Generic.List`1<ProjectM.UI.StationBonusEntry/Data>()

		list..ctor()
		this._BonusDatas = list
		System.Collections.Generic.List`1<WorkstationRecipeGridSelectionEntry/Data> list2 = new System.Collections.Generic.List`1<WorkstationRecipeGridSelectionEntry/Data>()

		list2..ctor()
		this._RecipesDatas = list2
		System.Collections.Generic.List`1<ItemGridSelectionEntry/Data> list3 = new System.Collections.Generic.List`1<ItemGridSelectionEntry/Data>()

		list3..ctor()
		this._OutputDatas = list3
		System.Collections.Generic.Dictionary`2<System.Int32,System.Collections.Generic.List`1<CostData>> dictionary = new System.Collections.Generic.Dictionary`2<System.Int32,System.Collections.Generic.List`1<CostData>>()

		dictionary..ctor()
		this._CachedRecipeRequirements = dictionary

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PrisonSubMenuMapper
	System.Void OnCreateForCompiler()

		base..ctor()
		return


