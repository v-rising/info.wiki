Type: InventorySubMenuMapper


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventorySubMenuMapper
	System.Void OnStartRunning()

		Unity.Entities.EntityQueryBuilder entities = .Entities
		System.Int32 112 = 112
		  = entities.
		  = entities.
		  = entities.
		  = entities.

		..ctor(this, {'<OnStartRunning>b__20_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.UI.InventorySubMenu>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventorySubMenuMapper
	System.Void OnStopRunning()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventorySubMenuMapper
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'InventorySubMenu' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local1[0] = componentType

		[instruction error - managed method being called is null]
		this._Query = constant24
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[3]

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'LocalUser' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		local7[0] = componentType2

		System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'Controller' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle3) //(Type type)
		local7[1] = componentType3

		System.Type typeFromHandle4 = System.Type.GetTypeFromHandle({'User' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle4) //(Type type)
		local7[2] = componentType4

		[instruction error - managed method being called is null]
		Unity.Entities.EntityQuery _Query = this._Query
		this._LocalPlayerQuery = constant35

		base.RequireForUpdate(_Query) //(EntityQuery query)
		ulong local23 = 0
		System.Int32 4 = 4

		..ctor(256, 4) //(Int32 capacity, Allocator allocator)
		this._UnlockedRecipes = local23

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.ProgressionDependencySystem existingSystem2 = world2.GetExistingSystem<ProjectM.ProgressionDependencySystem>()
		this._ProgressionDependencySystem = existingSystem2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventorySubMenuMapper
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventorySubMenuMapper
	System.Void OnUpdate()
		ProjectM.UI.InventorySubMenuMapper/<>c__DisplayClass24_0 enumeratorInstance = new ProjectM.UI.InventorySubMenuMapper/<>c__DisplayClass24_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this
		ulong local5 = 0

		System.Boolean boolean = base.HasSingleton<ProjectM.Network.LocalUser>()

		if (boolean != False)

		    Unity.Entities.Entity singletonEntity = base.GetSingletonEntity<ProjectM.Network.LocalUser>()
		    enumeratorInstance.localUser2 = singletonEntity

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    ProjectM.Controller componentData = .GetComponentData<ProjectM.Controller>()
		    System.Int32 version = componentData.PreviouslyControlled.Version

		    System.Boolean boolean2 = .TryGetSyncedEntity()

		    if (boolean2 != False)

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager
		        Unity.Entities.Entity localPlayer = enumeratorInstance.localPlayer

		        System.Boolean boolean3 = .Exists(localPlayer) //(Entity entity)

		        if (boolean3 != False)
		            System.Collections.Generic.List`1<ProjectM.UI.VBloodAbilityEntry/Data> _VBloodAbilityEntriesCache = this._VBloodAbilityEntriesCache

		            _VBloodAbilityEntriesCache.Clear()
		            System.Collections.Generic.List`1<ProjectM.UI.VBloodShapeshiftEntry/Data> _VBloodShapeshiftEntriesCache = this._VBloodShapeshiftEntriesCache

		            _VBloodShapeshiftEntriesCache.Clear()
		            System.Collections.Generic.List`1<ProjectM.UI.VBloodPowerEntry/Data> _VBloodPowerEntriesCache = this._VBloodPowerEntriesCache

		            _VBloodPowerEntriesCache.Clear()
		            System.Collections.Generic.List`1<ProjectM.UI.VBloodAbilityEntry/Data> _VBloodSelectAbilityEntriesCache = this._VBloodSelectAbilityEntriesCache

		            _VBloodSelectAbilityEntriesCache.Clear()

		            System.Boolean boolean4 = base.HasSingleton<ProjectM.ServerTime>()

		            if (boolean4 != False)

		                ProjectM.ServerTime singleton = .GetSingleton<ProjectM.ServerTime>()
		            endif
                    

		            Unity.Entities.World world = base.World

		            ProjectM.GameDataSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.GameDataSystem>()
		            enumeratorInstance.gameDataSystem = orCreateSystem
		            ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		            Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem._PrefabGuidToEntityMap
		            enumeratorInstance.prefabLookupMap = _PrefabGuidToEntityMap

		            Unity.Entities.BufferFromEntity`1<ProjectM.RecipeOutputBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.RecipeOutputBuffer>()
		            enumeratorInstance.getOutputItems = constant64
		              = bufferFromEntity.
		            enumeratorInstance. = 

		            Unity.Entities.EntityQueryBuilder entities = .Entities
		            System.Int32 112 = 112
		              = entities.
		              = entities.
		              = entities.
		              = entities.

		            ..ctor(enumeratorInstance, {'<OnUpdate>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		            .ForEach<ProjectM.UI.InventorySubMenu>()
		        endif
                
		        return
		    endif
            
		    ulong local46 = 0

		    [instruction error - managed method being called is null]
		    ulong local47 = 0
		    enumeratorInstance.localUser2 = boolean

		    [instruction error - managed method being called is null]
		    enumeratorInstance.localPlayer = boolean
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventorySubMenuMapper
	System.Int32 GetItemCount(System.Collections.Generic.List`1<ItemGridSelectionEntry/Data> itemSlotDatas)
		. = 18446744073709551614
		System.Int32 112 = 112
		ulong local4 = 0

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

		    System.Boolean boolean2 = .HasValue()

		    if (boolean2 != False)
		        local4 += 1
		    endif
            

		    .Dispose()

		    if (local14 != 0)
                goto INSN_180CC30D1
            endif
		    return local4
		    throw new System.NullReferenceException()

		    INSN_180CC30D1:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventorySubMenuMapper
	ProjectM.Network.NetworkId GetLocalPlayerInventory()

		Unity.Entities.Entity localPlayer = this.GetLocalPlayer()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		ProjectM.Network.NetworkId componentData = .GetComponentData<ProjectM.Network.NetworkId>(localPlayer) //(Entity entity)
		return componentData



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventorySubMenuMapper
	Unity.Entities.Entity GetLocalPlayer()
		ulong local2 = 0
		ulong local3 = 0
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<ProjectM.Controller> nativeArray = .ToComponentDataArray<ProjectM.Controller>()

		if ( > local2)
		      = .

		    System.Boolean boolean = .TryGetSyncedEntity(local2) //(Entity& entity)

		    if (boolean != False)
		    else
		    endif
            
		    throw new System.MissingMethodException()

		    if (constant16 != 0)
                goto INSN_180CC329C
            endif

		    if (local12 == 0)
                goto INSN_180CC328A
            endif
		    System.UInt32 local14 = local12 - 1

		    if ( != 74)
                goto INSN_180CC328A
            endif
		    return local2

		    INSN_180CC328A:
		    ulong local15 = 0

		    [instruction error - managed method being called is null]
		    return local2

		    INSN_180CC329C:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventorySubMenuMapper
	Unity.Entities.Entity GetLocalUser()
		ulong local2 = 0
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()

		if ( > local2)
		endif
        
		throw new System.MissingMethodException()

		if (constant9 != 0)
            goto INSN_180CC3356
        endif
		return local2

		INSN_180CC3356:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventorySubMenuMapper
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
                goto INSN_180CC3D38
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

		INSN_180CC3D38:
		ulong local19 = 0
		return local19



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventorySubMenuMapper
	System.Void .ctor()

		if (constant1 == 0)
		endif
        
		System.Collections.Generic.List`1<ItemGridSelectionEntry/Data> list = new System.Collections.Generic.List`1<ItemGridSelectionEntry/Data>()

		list..ctor()
		this._ItemSlotDatas = list
		System.Collections.Generic.List`1<ItemGridSelectionEntry/Data> list2 = new System.Collections.Generic.List`1<ItemGridSelectionEntry/Data>()

		list2..ctor()
		this._ArmorSlotDatas = list2
		System.Collections.Generic.List`1<ItemGridSelectionEntry/Data> list3 = new System.Collections.Generic.List`1<ItemGridSelectionEntry/Data>()

		list3..ctor()
		this._GrimoireSlotDatas = list3
		System.Collections.Generic.List`1<ItemGridSelectionEntry/Data> list4 = new System.Collections.Generic.List`1<ItemGridSelectionEntry/Data>()

		list4..ctor()
		this._CloakSlotDatas = list4
		System.Collections.Generic.List`1<ItemGridSelectionEntry/Data> list5 = new System.Collections.Generic.List`1<ItemGridSelectionEntry/Data>()

		list5..ctor()
		this._HeadSlotDatas = list5
		System.Collections.Generic.List`1<ProjectM.UI.CharacterAttributeEntry/Data> list6 = new System.Collections.Generic.List`1<ProjectM.UI.CharacterAttributeEntry/Data>()

		list6..ctor()
		this._AttributeDatas = list6
		System.Collections.Generic.List`1<WorkstationRecipeGridSelectionEntry/Data> list7 = new System.Collections.Generic.List`1<WorkstationRecipeGridSelectionEntry/Data>()

		list7..ctor()
		this._RecipesDatas = list7
		System.Collections.Generic.Dictionary`2<System.Int32,System.Collections.Generic.List`1<CostData>> dictionary = new System.Collections.Generic.Dictionary`2<System.Int32,System.Collections.Generic.List`1<CostData>>()

		dictionary..ctor()
		this._CachedRecipeRequirements = dictionary
		System.Collections.Generic.List`1<ProjectM.UI.VBloodAbilityEntry/Data> list8 = new System.Collections.Generic.List`1<ProjectM.UI.VBloodAbilityEntry/Data>()

		list8..ctor()
		this._VBloodAbilityEntriesCache = list8
		System.Collections.Generic.List`1<ProjectM.UI.VBloodAbilityEntry/Data> list9 = new System.Collections.Generic.List`1<ProjectM.UI.VBloodAbilityEntry/Data>()

		list9..ctor()
		this._VBloodSelectAbilityEntriesCache = list9
		System.Collections.Generic.List`1<ProjectM.UI.VBloodShapeshiftEntry/Data> list10 = new System.Collections.Generic.List`1<ProjectM.UI.VBloodShapeshiftEntry/Data>()

		list10..ctor()
		this._VBloodShapeshiftEntriesCache = list10
		System.Collections.Generic.List`1<ProjectM.UI.VBloodPowerEntry/Data> list11 = new System.Collections.Generic.List`1<ProjectM.UI.VBloodPowerEntry/Data>()

		list11..ctor()
		this._VBloodPowerEntriesCache = list11

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventorySubMenuMapper
	static System.Void .cctor()
		System.Collections.Generic.List`1<ProjectM.AbilityTypeEnum> list = new System.Collections.Generic.List`1<ProjectM.AbilityTypeEnum>()

		list..ctor()

		list.Add(2) //(T item)

		list.Add(5) //(T item)

		list.Add(6) //(T item)

		list.Add(7) //(T item)
		ProjectM.UI.InventorySubMenuMapper.VBloodAbilityTypes = list
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventorySubMenuMapper
	System.Void <OnStartRunning>b__20_0(Unity.Entities.Entity menuEntity, ProjectM.UI.InventorySubMenu menu)
		ProjectM.UISoundMapping soundMapping = menu.SoundMapping
		this._SoundMapping = soundMapping

		if ( != 0)

		    Unity.Entities.EntityManager entityManager = base.EntityManager
		    ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		    System.Func`1<ProjectM.Network.NetworkId> func = new System.Func`1<ProjectM.Network.NetworkId>()

		    func..ctor(this, {'GetLocalPlayerInventory' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		    ProjectM.UISoundMapping _SoundMapping = this._SoundMapping

		    ProjectM.UI.InventoryDragHelper.SetupStandardInventorySubMenu(entityManager, _PrefabCollectionSystem, menu, func, _SoundMapping) //(EntityManager entityManager, PrefabCollectionSystem prefabCollectionSystem, InventorySubMenu inventorySubMenu, Func`1 getFromInventory, UISoundMapping soundMapping)
		endif
        
		ProjectM.UI.InventorySubMenu/MenuSettings _Settings = menu._Settings
		ProjectM.UI.InventorySubMenu/MenuSettings _Settings2 = menu._Settings
		menu.<CurrentTab>k__BackingField = _Settings2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventorySubMenuMapper
	System.Void OnCreateForCompiler()

		this.OnStopRunning()
		return


