Type: ActionBarParentMapper


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ActionBarParentMapper
	System.Void GetConsumedInputs(ProjectM.ControllerType controllerType, ProjectM.InputFlag& keyFlags, ProjectM.AnalogInput& analogFlags)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ActionBarParentMapper
	System.Void HandleInput(ProjectM.InputState inputState)
		ulong local2 = 0

		System.Boolean isInputDown = inputState.IsInputDown(1024) //(InputFlag flag)

		if (isInputDown != False)

		    System.Boolean isInputPressed = inputState.IsInputPressed(0x200000000000000) //(InputFlag flag)

		    if (isInputPressed == False)

		        this.TryUseSlot(local2) //(Int32 slotIndex)
		    endif
            
		    local2 += 1
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ActionBarParentMapper
	System.Void TryUseSlot(System.Int32 slotIndex)
		. = 18446744073709551614
		ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local8 = 0

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>TryUseSlot_LambdaJob0_entityQuery = this.<>TryUseSlot_LambdaJob0_entityQuery
		Unity.Profiling.ProfilerMarker <>TryUseSlot_LambdaJob0_profilerMarker = this.<>TryUseSlot_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		.Execute(this, <>TryUseSlot_LambdaJob0_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local8) //(IntPtr markerPtr)

		if (constant7 == 0)

		    .WriteToDisplayClass()
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ActionBarParentMapper
	System.Void TryStartBuildingFromInventoryItem(ProjectM.PrefabGUID itemType)
		ulong local2 = 0
		System.Int32 local3 = itemType.GuidHash

		Unity.Entities.World world = base.World

		ProjectM.UI.HUDMenuType currentMenu = ProjectM.UI.HUDMenuManager.GetCurrentMenu(world) //(World clientWorld)

		if (currentMenu != 1)
		    ProjectM.UI.UIDataSystem _UIDataSystem = this._UIDataSystem
		    Unity.Entities.Entity controlledEntity = _UIDataSystem.LocalUser.ControlledEntity

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    System.Boolean boolean = ProjectM.InventoryUtilities.TryGetInventory(entityManager, controlledEntity, local2) //(EntityManager entityManager, Entity entity, NativeArray`1& inventory)

		    if (boolean != False)

		        System.Int32 itemSlot = ProjectM.InventoryUtilities.GetItemSlot()
		        ProjectM.UI.BuildMenuMapper _BuildMenuMapper = this._BuildMenuMapper

		        _BuildMenuMapper.TryStartBuildingFromInventoryItem()
		    endif
            
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ActionBarParentMapper
	System.Void TryToggleEquippable(ProjectM.PrefabGUID itemType, Unity.Entities.Entity itemEntity)
		System.Int32 local3 = itemType.GuidHash
		ulong local4 = 0
		ProjectM.UI.UIDataSystem _UIDataSystem = this._UIDataSystem
		Unity.Entities.Entity controlledEntity = _UIDataSystem.LocalUser.ControlledEntity

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = ProjectM.InventoryUtilities.TryGetInventory(entityManager, controlledEntity, local4) //(EntityManager entityManager, Entity entity, NativeArray`1& inventory)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    ProjectM.Equipment componentData = .GetComponentData<ProjectM.Equipment>()

		    System.Int32 itemSlot = ProjectM.InventoryUtilities.GetItemSlot()

		    System.Boolean isEquipped = .IsEquipped()

		    if (isEquipped != False)
                goto INSN_18255590F
            endif

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager

		    System.Boolean boolean2 = .HasComponent<ProjectM.EquippableData>(itemEntity) //(Entity entity)

		    if (boolean2 == False)
		    else

		        Unity.Entities.EntityManager entityManager4 = base.EntityManager

		        ProjectM.EquippableData componentData2 = .GetComponentData<ProjectM.EquippableData>()

		        System.Boolean isInventoryEquipped = ProjectM.EquipmentTypeExtensions.IsInventoryEquipped()
		    endif
            

		    Unity.Entities.EntityManager entityManager5 = base.EntityManager

		    ProjectM.InventoryUtilities_Events.SendTryEquipItem()
		endif
        
		return

		INSN_18255590F:
		ulong local47 = 0

		ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		ProjectM.InterfaceSettings interface = clientSettings.Interface

		if (interface.ToggleEquipMode == False)
            goto INSN_1825558F6
        endif

		Unity.Entities.EntityManager entityManager6 = base.EntityManager

		ProjectM.InventoryUtilities_Events.SendTryUnequipItem()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ActionBarParentMapper
	System.Void TryUseItemAtSlot(System.Int32 slotIndex, Unity.Entities.Entity itemEntity)

		Unity.Entities.EntityManager entityManager = base.EntityManager

		ProjectM.InventoryUtilities_Events.SendTryUseItem(entityManager, slotIndex, itemEntity) //(EntityManager entityManager, Int32 slotIndex, Entity targetItem)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ActionBarParentMapper
	System.Void OnCreate()
		ulong local1 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		this._InputSystem = inputSystem

		Unity.Entities.World world = base.World

		ProjectM.GameDataSystem existingSystem = world.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.UI.BuildMenuMapper existingSystem2 = world2.GetExistingSystem<ProjectM.UI.BuildMenuMapper>()
		this._BuildMenuMapper = existingSystem2

		Unity.Entities.World world3 = base.World

		ProjectM.UI.UIDataSystem existingSystem3 = world3.GetExistingSystem<ProjectM.UI.UIDataSystem>()
		this._UIDataSystem = existingSystem3

		Unity.Entities.World world4 = base.World

		ProjectM.GameplayInputSystem existingSystem4 = world4.GetExistingSystem<ProjectM.GameplayInputSystem>()
		this._GameplayInputSystem = existingSystem4
		System.Collections.Generic.List`1<ProjectM.UI.ActionBarEntry/Data> list = new System.Collections.Generic.List`1<ProjectM.UI.ActionBarEntry/Data>()

		list..ctor(10) //(Int32 capacity)
		this._Entries = list
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ActionBarParentMapper
	System.Void OnStartRunning()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ActionBarParentMapper
	System.Void OnStopRunning()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		_InputSystem.RemoveInputContext(this) //(IInputContext inputContext)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ActionBarParentMapper
	System.Void OnEntryRightClicked(System.Int32 index)

		this.TryUseSlot(index) //(Int32 slotIndex)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ActionBarParentMapper
	System.Void OnEntryBeginDragAction(System.Int32 index)
		ProjectM.UI.UIDataSystem _UIDataSystem = this._UIDataSystem
		ulong local3 = 0
		Unity.Entities.Entity controlledEntity = _UIDataSystem.LocalUser.ControlledEntity

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = ProjectM.InventoryUtilities.TryGetInventory(entityManager, controlledEntity, local3) //(EntityManager entityManager, Entity entity, NativeArray`1& inventory)

		if (boolean != False)
		    ulong local9 = 0

		    [instruction error - managed method being called is null]

		    System.Boolean boolean2 = ProjectM.PrefabGUID.op_Inequality(local9, local3) //(PrefabGUID guid1, PrefabGUID guid2)

		    if (boolean2 != False)
		        ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem

		        ProjectM.ManagedDataRegistry managedDataRegistry = _GameDataSystem.ManagedDataRegistry

		        System.Boolean boolean3 = .TryGet<ProjectM.ManagedItemData>()

		        if (boolean3 != False)
		              = local3.

		            Unity.Entities.EntityManager entityManager2 = base.EntityManager

		            ProjectM.Network.NetworkId componentData = .GetComponentData<ProjectM.Network.NetworkId>(controlledEntity) //(Entity entity)

		            ProjectM.UI.StunDragData.SetData(local3, "ActionBarDrag", componentData) //(Sprite viewIcon, String type, Object data)
		        endif
                
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ActionBarParentMapper
	System.Void OnEntryEndDragAction(System.Int32 index)
		ulong local2 = 0
		ulong local3 = 0

		System.Boolean boolean = ProjectM.UI.StunDragData.TryGetData<ProjectM.UI.InventoryDragData>(local2, local3) //(T& data, String type)

		if (boolean != False)
		    ProjectM.UI.UIDataSystem _UIDataSystem = this._UIDataSystem
		    Unity.Entities.Entity controlledEntity = _UIDataSystem.LocalUser.ControlledEntity

		    Unity.Entities.EntityManager entityManager = base.EntityManager
		    System.Int32 _SlotHovered = this._SlotHovered

		    System.Boolean boolean2 = ProjectM.EventHelper.TryMoveToInventory(entityManager, controlledEntity, local2, controlledEntity, _SlotHovered) //(EntityManager entityManager, Entity fromEntity, Int32 fromIndex, Entity toEntity, Int32 toIndex)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ActionBarParentMapper
	System.Void OnUpdate()

		this.UpdateEntriesList()

		this.UpdateUI()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ActionBarParentMapper
	System.Void UpdateUI()
		ProjectM.InputSystem _InputSystem = this._InputSystem
		ProjectM.GameplayInputSystem _GameplayInputSystem = this._GameplayInputSystem

		System.Boolean isContextRegistered = _InputSystem.IsContextRegistered(_GameplayInputSystem) //(IInputContext inputContext)

		if (isContextRegistered != False)
		    ProjectM.UI.UIDataSystem _UIDataSystem = this._UIDataSystem
		    ProjectM.UI.ActionBarParent actionBar = _UIDataSystem.UI.ActionBar
		    ulong local8 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Equality(actionBar, local8) //(Object x, Object y)

		    if (boolean == False)
		        ulong local10 = 0

		        if (this._InitializedUI == local10)
		            ProjectM.InputSystem _InputSystem2 = this._InputSystem
		            this._InitializedUI = True

		            Unity.Entities.World world = base.World
		            System.Int64 local14 = 900

		            _InputSystem2.AddInputContext(this, world, local14) //(IInputContext inputContext, World contextOwner, Int32 order)
		            ProjectM.UI.UIDataSystem _UIDataSystem2 = this._UIDataSystem
		            System.Int32 32 = 32
		            ProjectM.UI.ActionBarParent actionBar2 = _UIDataSystem2.UI.ActionBar
		            System.Collections.Generic.List`1<ProjectM.UI.ActionBarEntry> entries = actionBar2.Entries

		            if (local10 < )
		                ProjectM.UI.ActionBarParent actionBar3 = _UIDataSystem2.UI.ActionBar
		                System.Collections.Generic.List`1<ProjectM.UI.ActionBarEntry> entries2 = actionBar3.Entries
		                ulong local20 = 0

		                System.ThrowHelper.ThrowArgumentOutOfRangeException()
		                T[] _items = entries2._items
		                 local22 = _items[]
		                System.Action`1<System.Int32> action = new System.Action`1<System.Int32>()

		                action..ctor(this, {'OnEntryRightClicked' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		                action. = action
		                System.Action`1<System.Int32> action2 = new System.Action`1<System.Int32>()

		                action2..ctor(this, {'OnEntryBeginDragAction' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		                action2. = action2
		                System.Action`1<System.Int32> action3 = new System.Action`1<System.Int32>()

		                action3..ctor(this, {'OnEntryEndDragAction' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		                action3. = action3
		                ProjectM.UI.UIDataSystem _UIDataSystem3 = this._UIDataSystem
		                local10 += 1
		                 += 8
		            endif
                    
		            ProjectM.UI.UIDataSystem _UIDataSystem4 = this._UIDataSystem
		            System.Collections.Generic.List`1<ProjectM.UI.ActionBarEntry/Data> _Entries = this._Entries
		            ProjectM.UI.ActionBarParent actionBar4 = _UIDataSystem4.UI.ActionBar
		            this._SlotHovered = 4294967295

		            if (local10 < )
		                System.Collections.Generic.List`1<ProjectM.UI.ActionBarEntry> entries3 = actionBar4.Entries

		                if (local10 < )

		                    if ( != local10)
		                        this._SlotHovered = local10
		                    endif
                            
		                    System.Collections.Generic.List`1<ProjectM.UI.ActionBarEntry/Data> _Entries2 = this._Entries
		                    ulong local32 = 0

		                    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		                    T[] _items2 = _Entries2._items
		                    System.Collections.Generic.List`1<ProjectM.UI.ActionBarEntry> entries4 = actionBar4.Entries
		                    T t = _items2[local10]
		                    ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem

		                    _items2.SetData()
		                    System.Collections.Generic.List`1<ProjectM.UI.ActionBarEntry/Data> _Entries3 = this._Entries
		                    local10 += 1
		                    local10 += 64

		                    if (_Entries3 == 0)
		                    endwhile
                            
		                    goto INSN_182556650
                            
		                else
		                    System.Int32 _size = _Entries._size
		                    System.Collections.Generic.List`1<ProjectM.UI.ActionBarEntry> entries5 = actionBar4.Entries
		                    System.Int32 _size2 = entries5._size

		                    if (_size < _size2)
		                        ulong local42 = 0

		                        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		                        T[] _items3 = entries5._items
		                         local44 = _items3[]

		                        if ("{il2cpp array field local44->}" != local10)

		                            UnityEngine.GameObject gameObject = local44.gameObject
		                            ulong local48 = 0

		                            gameObject.SetActive(local48) //(Boolean value)
		                            local44. = local10
		                        endif
                                
		                        _size += 1
		                         += 8
		                    endif
                            
		                    return
		                endif
                        
		                throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ActionBarParentMapper
	System.Void UpdateEntriesList()
		ulong local4 = 0
		System.Collections.Generic.List`1<ProjectM.UI.ActionBarEntry/Data> _Entries = this._Entries

		_Entries.Clear()
		ProjectM.UI.UIDataSystem _UIDataSystem = this._UIDataSystem
		Unity.Entities.Entity controlledEntity = _UIDataSystem.LocalUser.ControlledEntity

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = ProjectM.InventoryUtilities.TryGetInventory()

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    System.Boolean boolean2 = this.HasComponent<ProjectM.Equipment>(controlledEntity) //(Entity entity)

		    if (boolean2 != False)
		        ulong local15 = 0

		        Unity.Entities.EntityManager entityManager3 = base.EntityManager

		        ProjectM.Equipment componentData = this.GetComponentData<ProjectM.Equipment>(local15) //(Entity entity)
		        ulong local18 = 0
		        this. = constant20
		        ProjectM.NetworkedEntity armorChestSlotEntity = componentData.ArmorChestSlotEntity
		        this. = armorChestSlotEntity
		        ProjectM.NetworkedEntity weaponSlotEntity = componentData.WeaponSlotEntity
		        this. = weaponSlotEntity
		        ProjectM.NetworkedEntity grimoireSlotEntity = componentData.GrimoireSlotEntity
		        this. = grimoireSlotEntity
		        ProjectM.NetworkedEntity armorFootgearSlotEntity = componentData.ArmorFootgearSlotEntity
		        this. = armorFootgearSlotEntity
		        ProjectM.NetworkedEntity armorLegsSlotEntity = componentData.ArmorLegsSlotEntity
		        this. = armorLegsSlotEntity
		        ProjectM.NetworkedEntity clothChestSlotEntity = componentData.ClothChestSlotEntity
		        this. = clothChestSlotEntity
		        ProjectM.NetworkedEntity clothLegsSlotEntity = componentData.ClothLegsSlotEntity
		        this. = clothLegsSlotEntity
		        this. = constant21
		        ProjectM.NetworkedEntity armorChestSlotEntity2 = componentData.ArmorChestSlotEntity
		        this.m_StatePtr = armorChestSlotEntity2
		        ProjectM.NetworkedEntity weaponSlotEntity2 = componentData.WeaponSlotEntity
		        this._GameDataSystem = weaponSlotEntity2
		        ProjectM.NetworkedEntity grimoireSlotEntity2 = componentData.GrimoireSlotEntity
		        this._GameplayInputSystem = grimoireSlotEntity2
		        ProjectM.NetworkedEntity armorFootgearSlotEntity2 = componentData.ArmorFootgearSlotEntity
		        this._InitializedUI = armorFootgearSlotEntity2
		        ProjectM.NetworkedEntity armorLegsSlotEntity2 = componentData.ArmorLegsSlotEntity
		        this._SlotHovered = armorLegsSlotEntity2
		        ProjectM.NetworkedEntity clothChestSlotEntity2 = componentData.ClothChestSlotEntity
		        this.<>TryUseSlot_LambdaJob0_entityQuery.__seqno = clothChestSlotEntity2
		        ulong local32 = 0
		        ulong local33 = 0

		        while (local32 < 216)
		            ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem
		            Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> ItemHashLookupMap = _GameDataSystem.<ItemHashLookupMap>k__BackingField

		            System.Boolean boolean3 = this.TryGetValue()

		            if (boolean3 == False)
		            else
		                ulong local40 = 0

		                Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()
		                ulong local43 = 0

		                System.Boolean isEquipped = .IsEquipped(syncedEntityOrNull) //(Entity itemEntity)

		                Unity.Entities.EntityManager entityManager4 = base.EntityManager

		                System.Boolean boolean4 = EntityManagerExtensions.TryGetComponentData<ProjectM.Shared.Durability>(entityManager4, syncedEntityOrNull, local43) //(EntityManager entityManager, Entity entity, T& component)

		                if (boolean4 != False)
		                endif
                        
		                ulong local49 = 0

		                System.Boolean boolean5 = .TryGetSyncedEntity(syncedEntityOrNull) //(Entity& entity)

		                if (boolean5 == False)
                            goto INSN_18255612B
                        endif
		                ulong local51 = 0

		                Unity.Entities.EntityManager entityManager5 = base.EntityManager

		                System.Boolean boolean6 = EntityManagerExtensions.TryGetComponentData<ProjectM.StoredBlood>(entityManager5, local51, local49) //(EntityManager entityManager, Entity entity, T& component)

		                if (boolean6 == False)
                            goto INSN_18255612B
                        endif
		                ProjectM.GameDataSystem _GameDataSystem2 = this._GameDataSystem
		                ulong local55 = 0

		                ProjectM.ManagedDataRegistry managedDataRegistry = _GameDataSystem2.ManagedDataRegistry

		                System.Boolean boolean7 = _GameDataSystem2.TryGet<ProjectM.UI.ManagedUnitBloodTypeData>(local55, local49) //(PrefabGUID prefabGUID, T& component)

		                if (boolean7 == False)
                            goto INSN_18255612B
                        endif
		                ulong local58 = 0
		                  = local55.

		                _GameDataSystem2..ctor(local55) //(T value)

		                INSN_18255612B:
		                ulong local59 = 0

		                Unity.Entities.Entity syncedEntityOrNull2 = .GetSyncedEntityOrNull()
		                ulong local63 = 0
		            endif
                    
		            System.Collections.Generic.List`1<ProjectM.UI.ActionBarEntry/Data> _Entries2 = this._Entries

		            _Entries2.Add(local63) //(T item)
		            local18 += 1
		            local32 += 24
		        endwhile
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ActionBarParentMapper
	System.Void .ctor()
		this._SlotHovered = 4294967295

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ActionBarParentMapper
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalControlled>()
		local5[0] = componentType
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		ulong local8 = 0
		ulong local9 = 0
		System.Int32 constant26 = 1
		this.<>TryUseSlot_LambdaJob0_entityQuery = constant25

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("TryUseSlot_LambdaJob0", {'constant26' (constant value of type System.UInt16)}, local8, local9) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>TryUseSlot_LambdaJob0_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ActionBarParentMapper
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForTryUseSlot_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalControlled>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()


