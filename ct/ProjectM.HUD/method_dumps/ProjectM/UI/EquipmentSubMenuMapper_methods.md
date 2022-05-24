Type: EquipmentSubMenuMapper


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.EquipmentSubMenuMapper
	System.Void OnStartRunning()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.EquipmentSubMenuMapper
	System.Void OnStopRunning()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.EquipmentSubMenuMapper
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'EquipmentSubMenu' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local1[0] = componentType

		[instruction error - managed method being called is null]
		this._Query = constant18

		base.RequireForUpdate()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.EquipmentSubMenuMapper
	System.Void OnUpdate()

		Unity.Entities.EntityQueryBuilder entities = .Entities
		System.Int32 112 = 112
		  = entities.
		  = entities.
		  = entities.
		  = entities.

		..ctor(this, {'<OnUpdate>b__8_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.UI.EquipmentSubMenu>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.EquipmentSubMenuMapper
	static System.Void TryAddEquipmentItem(Unity.Entities.EntityManager entityManager, System.Collections.Generic.List`1<ItemGridSelectionEntry/Data> gridSelectionList, ProjectM.GameDataSystem gameDataSystem, ProjectM.PrefabGUID itemHash, ProjectM.NetworkedEntity itemEntity, UnityEngine.Sprite slotTypeSprite)
		System.Int32 local6 = itemHash.GuidHash
		ulong local7 = 0
		System.Int32 112 = 112
		ulong local9 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (local7 != 0)

		    ProjectM.ManagedDataRegistry managedDataRegistry = gameDataSystem.ManagedDataRegistry

		    System.Boolean boolean = .TryGet<ProjectM.ManagedItemData>()

		    if (boolean != False)
		        ulong local14 = 0

		        System.Boolean boolean2 = .TryGetSyncedEntity(local7) //(Entity& entity)

		        System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.Shared.Durability>(entityManager, local7, local14) //(EntityManager entityManager, Entity entity, T& component)

		        if (boolean3 != False)
		            ulong local18 = 0
		        endif
                
		          = local7.

		        gridSelectionList.Add(local7) //(T item)
		        return
		    endif
            
		endwhile
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.EquipmentSubMenuMapper
	System.Void .ctor()
		System.Collections.Generic.List`1<ItemGridSelectionEntry/Data> list = new System.Collections.Generic.List`1<ItemGridSelectionEntry/Data>()

		list..ctor()
		this._ArmorSlotDatas = list
		System.Collections.Generic.List`1<ItemGridSelectionEntry/Data> list2 = new System.Collections.Generic.List`1<ItemGridSelectionEntry/Data>()

		list2..ctor()
		this._WeaponSlotDatas = list2
		System.Collections.Generic.List`1<ItemGridSelectionEntry/Data> list3 = new System.Collections.Generic.List`1<ItemGridSelectionEntry/Data>()

		list3..ctor()
		this._CloakSlotDatas = list3
		System.Collections.Generic.List`1<ItemGridSelectionEntry/Data> list4 = new System.Collections.Generic.List`1<ItemGridSelectionEntry/Data>()

		list4..ctor()
		this._HeadSlotDatas = list4

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.EquipmentSubMenuMapper
	System.Void <OnUpdate>b__8_0(Unity.Entities.Entity menuEntity, ProjectM.UI.EquipmentSubMenu menu)
		ProjectM.UI.EquipmentSubMenuMapper/<>c__DisplayClass8_0 enumeratorInstance = new ProjectM.UI.EquipmentSubMenuMapper/<>c__DisplayClass8_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this
		enumeratorInstance.menu = menu

		Unity.Entities.World world = base.World

		ProjectM.GameDataSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.GameDataSystem>()
		enumeratorInstance.gameDataSystem = orCreateSystem
		System.Collections.Generic.List`1<ItemGridSelectionEntry/Data> _ArmorSlotDatas = this._ArmorSlotDatas

		_ArmorSlotDatas.Clear()

		Unity.Entities.EntityQueryBuilder entities = _ArmorSlotDatas.Entities
		System.Int32 112 = 112
		  = entities.
		  = entities.
		  = entities.
		  = entities.

		..ctor(enumeratorInstance, {'<OnUpdate>b__1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.Controller, ProjectM.Network.LocalUser>()
		ProjectM.UI.EquipmentSubMenu menu = enumeratorInstance.menu
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> armorSelectionGroup = menu.ArmorSelectionGroup
		ulong local25 = 0
		System.Collections.Generic.List`1<ItemGridSelectionEntry/Data> _ArmorSlotDatas2 = this._ArmorSlotDatas

		armorSelectionGroup.Refresh(_ArmorSlotDatas2, local25) //(List`1 entries, Boolean selectOnMouseDown)
		System.Collections.Generic.List`1<ItemGridSelectionEntry/Data> _WeaponSlotDatas = this._WeaponSlotDatas

		_WeaponSlotDatas.Clear()

		Unity.Entities.EntityQueryBuilder entities2 = _WeaponSlotDatas.Entities
		System.Int32 112 = 112
		  = entities2.
		  = entities2.
		  = entities2.
		  = entities2.

		..ctor(enumeratorInstance, {'<OnUpdate>b__2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.Controller, ProjectM.Network.LocalUser>()
		ProjectM.UI.EquipmentSubMenu menu2 = enumeratorInstance.menu
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> weaponSelectionGroup = menu2.WeaponSelectionGroup
		ulong local42 = 0
		System.Collections.Generic.List`1<ItemGridSelectionEntry/Data> _WeaponSlotDatas2 = this._WeaponSlotDatas

		weaponSelectionGroup.Refresh(_WeaponSlotDatas2, local42) //(List`1 entries, Boolean selectOnMouseDown)
		System.Collections.Generic.List`1<ItemGridSelectionEntry/Data> _CloakSlotDatas = this._CloakSlotDatas

		_CloakSlotDatas.Clear()

		Unity.Entities.EntityQueryBuilder entities3 = _CloakSlotDatas.Entities
		System.Int32 112 = 112
		  = entities3.
		  = entities3.
		  = entities3.
		  = entities3.

		..ctor(enumeratorInstance, {'<OnUpdate>b__3' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.Controller, ProjectM.Network.LocalUser>()
		ProjectM.UI.EquipmentSubMenu menu3 = enumeratorInstance.menu
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> cloakSelectionGroup = menu3.CloakSelectionGroup
		ulong local59 = 0
		System.Collections.Generic.List`1<ItemGridSelectionEntry/Data> _CloakSlotDatas2 = this._CloakSlotDatas

		cloakSelectionGroup.Refresh(_CloakSlotDatas2, local59) //(List`1 entries, Boolean selectOnMouseDown)
		System.Collections.Generic.List`1<ItemGridSelectionEntry/Data> _HeadSlotDatas = this._HeadSlotDatas

		_HeadSlotDatas.Clear()

		Unity.Entities.EntityQueryBuilder entities4 = _HeadSlotDatas.Entities
		System.Int32 112 = 112
		  = entities4.
		  = entities4.
		  = entities4.
		  = entities4.

		..ctor(enumeratorInstance, {'<OnUpdate>b__4' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.Controller, ProjectM.Network.LocalUser>()
		ProjectM.UI.EquipmentSubMenu menu4 = enumeratorInstance.menu
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> headSelectionGroup = menu4.HeadSelectionGroup
		ulong local76 = 0
		System.Collections.Generic.List`1<ItemGridSelectionEntry/Data> _HeadSlotDatas2 = this._HeadSlotDatas

		headSelectionGroup.Refresh(_HeadSlotDatas2, local76) //(List`1 entries, Boolean selectOnMouseDown)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.EquipmentSubMenuMapper
	System.Void OnCreateForCompiler()

		this.OnStartRunning()
		return


