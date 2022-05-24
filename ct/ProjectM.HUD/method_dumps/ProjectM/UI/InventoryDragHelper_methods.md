Type: InventoryDragHelper


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventoryDragHelper
	static System.Void SetupInventoryBeginDrag(Unity.Entities.EntityManager entityManager, ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> inventorySelectionGroup, System.Func`1<ProjectM.Network.NetworkId> getFromInventory, ProjectM.UISoundMapping soundMapping)
		ProjectM.UI.InventoryDragHelper/<>c__DisplayClass0_0 local4 = new ProjectM.UI.InventoryDragHelper/<>c__DisplayClass0_0()
		ulong local5 = 0

		local4..ctor()
		local4.inventorySelectionGroup = inventorySelectionGroup
		local4.getFromInventory = getFromInventory
		local4.entityManager = entityManager
		local4.soundMapping = soundMapping
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> local6 = local4.inventorySelectionGroup
		System.Action`2<System.Int32,UnityEngine.EventSystems.PointerEventData> local7 = new System.Action`2<System.Int32,UnityEngine.EventSystems.PointerEventData>()

		local7..ctor(local4, {'<SetupInventoryBeginDrag>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventoryDragHelper
	static System.Void SetupServantInventoryBeginDrag(Unity.Entities.EntityManager entityManager, ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> inventorySelectionGroup, Unity.Entities.Entity menuEntity, System.Func`2<Unity.Entities.Entity,ProjectM.Network.NetworkId> getFromInventory, ProjectM.UISoundMapping soundMapping)
		ProjectM.UI.InventoryDragHelper/<>c__DisplayClass1_0 local5 = new ProjectM.UI.InventoryDragHelper/<>c__DisplayClass1_0()
		ulong local6 = 0

		local5..ctor()
		local5.inventorySelectionGroup = inventorySelectionGroup
		local5.getFromInventory = getFromInventory
		local5.entityManager = entityManager
		local5.soundMapping = 0
		local5.menuEntity = menuEntity
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> local7 = local5.inventorySelectionGroup
		System.Action`2<System.Int32,UnityEngine.EventSystems.PointerEventData> local8 = new System.Action`2<System.Int32,UnityEngine.EventSystems.PointerEventData>()

		local8..ctor(local5, {'<SetupServantInventoryBeginDrag>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventoryDragHelper
	static System.Void SetupInventoryEndDrag(Unity.Entities.EntityManager entityManager, ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> inventorySelectionGroup, System.Func`1<ProjectM.Network.NetworkId> getToInventory, ProjectM.UISoundMapping soundMapping)
		ProjectM.UI.InventoryDragHelper/<>c__DisplayClass2_0 local4 = new ProjectM.UI.InventoryDragHelper/<>c__DisplayClass2_0()
		ulong local5 = 0

		local4..ctor()
		local4.getToInventory = getToInventory
		local4.entityManager = entityManager
		local4.inventorySelectionGroup = inventorySelectionGroup
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> local6 = local4.inventorySelectionGroup
		System.Action`1<System.Int32> local7 = new System.Action`1<System.Int32>()

		local7..ctor(local4, {'<SetupInventoryEndDrag>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventoryDragHelper
	static System.Void SetupServantInventoryEndDrag(Unity.Entities.EntityManager entityManager, ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> inventorySelectionGroup, Unity.Entities.Entity menuEntity, System.Func`2<Unity.Entities.Entity,ProjectM.Network.NetworkId> getToInventory, ProjectM.UISoundMapping soundMapping)
		ProjectM.UI.InventoryDragHelper/<>c__DisplayClass3_0 local5 = new ProjectM.UI.InventoryDragHelper/<>c__DisplayClass3_0()
		ulong local6 = 0

		local5..ctor()
		local5.getToInventory = getToInventory
		local5.menuEntity = menuEntity
		local5.entityManager = entityManager
		local5.inventorySelectionGroup = inventorySelectionGroup
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> local7 = local5.inventorySelectionGroup
		System.Action`1<System.Int32> local8 = new System.Action`1<System.Int32>()

		local8..ctor(local5, {'<SetupServantInventoryEndDrag>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventoryDragHelper
	static System.Void SetupUnequipItemSlot(Unity.Entities.EntityManager entityManager, ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> selectionGroup, System.Func`2<System.Int32,ProjectM.EquipmentType> getSlotEquipmentType)
		ProjectM.UI.InventoryDragHelper/<>c__DisplayClass4_0 enumeratorInstance = new ProjectM.UI.InventoryDragHelper/<>c__DisplayClass4_0()

		enumeratorInstance..ctor()
		enumeratorInstance.getSlotEquipmentType = getSlotEquipmentType
		enumeratorInstance.entityManager = entityManager

		if (selectionGroup != 0)
		    System.Action`1<System.Int32> action = new System.Action`1<System.Int32>()

		    action..ctor(enumeratorInstance, {'<SetupUnequipItemSlot>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		    action. = action
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventoryDragHelper
	static System.Void SetupEquipmentSlotEndDrag(Unity.Entities.EntityManager entityManager, ProjectM.PrefabCollectionSystem prefabCollectionSystem, ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> selectionGroup, ProjectM.UISoundMapping soundMapping)
		ProjectM.UI.InventoryDragHelper/<>c__DisplayClass5_0 local4 = new ProjectM.UI.InventoryDragHelper/<>c__DisplayClass5_0()
		ulong local5 = 0

		local4..ctor()
		local4.prefabCollectionSystem = prefabCollectionSystem
		local4.soundMapping = soundMapping
		local4.entityManager = entityManager
		local4.selectionGroup = selectionGroup
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> local6 = local4.selectionGroup

		if (local6 != 0)
		    System.Action`1<System.Int32> local7 = new System.Action`1<System.Int32>()

		    local7..ctor(local4, {'<SetupEquipmentSlotEndDrag>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventoryDragHelper
	static System.Void SetupServantEquipmentSlotEndDrag(Unity.Entities.EntityManager entityManager, ProjectM.PrefabCollectionSystem prefabCollectionSystem, ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> selectionGroup, Unity.Entities.Entity servantEntity, ProjectM.UISoundMapping soundMapping)
		ProjectM.UI.InventoryDragHelper/<>c__DisplayClass6_0 local5 = new ProjectM.UI.InventoryDragHelper/<>c__DisplayClass6_0()
		ulong local6 = 0

		local5..ctor()
		local5.prefabCollectionSystem = prefabCollectionSystem
		local5.soundMapping = 0
		local5.entityManager = entityManager
		local5.servantEntity = servantEntity
		local5.selectionGroup = selectionGroup
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> local7 = local5.selectionGroup

		if (local7 != 0)
		    System.Action`1<System.Int32> local8 = new System.Action`1<System.Int32>()

		    local8..ctor(local5, {'<SetupServantEquipmentSlotEndDrag>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventoryDragHelper
	static System.Void SetupEquipmentSlotBeginDrag(Unity.Entities.EntityManager entityManager, ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> selectionGroup, System.Func`2<System.Int32,ProjectM.EquipmentType> getSlotEquipmentType, ProjectM.UISoundMapping soundMapping)
		ProjectM.UI.InventoryDragHelper/<>c__DisplayClass7_0 local4 = new ProjectM.UI.InventoryDragHelper/<>c__DisplayClass7_0()
		ulong local5 = 0

		local4..ctor()
		local4.selectionGroup = selectionGroup
		local4.getSlotEquipmentType = getSlotEquipmentType
		local4.soundMapping = soundMapping
		local4.entityManager = entityManager
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> local6 = local4.selectionGroup

		if (local6 != 0)
		    System.Action`2<System.Int32,UnityEngine.EventSystems.PointerEventData> local7 = new System.Action`2<System.Int32,UnityEngine.EventSystems.PointerEventData>()

		    local7..ctor(local4, {'<SetupEquipmentSlotBeginDrag>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventoryDragHelper
	static System.Void SetupServantEquipmentSlotBeginDrag(Unity.Entities.EntityManager entityManager, ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> selectionGroup, Unity.Entities.Entity servantEntity, System.Func`2<System.Int32,ProjectM.EquipmentType> getSlotEquipmentType, ProjectM.UISoundMapping soundMapping)
		ProjectM.UI.InventoryDragHelper/<>c__DisplayClass8_0 local5 = new ProjectM.UI.InventoryDragHelper/<>c__DisplayClass8_0()
		ulong local6 = 0

		local5..ctor()
		local5.selectionGroup = selectionGroup
		local5.getSlotEquipmentType = getSlotEquipmentType
		local5.soundMapping = 0
		local5.servantEntity = servantEntity
		local5.entityManager = entityManager
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> local7 = local5.selectionGroup

		if (local7 != 0)
		    System.Action`2<System.Int32,UnityEngine.EventSystems.PointerEventData> local8 = new System.Action`2<System.Int32,UnityEngine.EventSystems.PointerEventData>()

		    local8..ctor(local5, {'<SetupServantEquipmentSlotBeginDrag>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventoryDragHelper
	static System.Void SetupStandardInventorySubMenu(Unity.Entities.EntityManager entityManager, ProjectM.PrefabCollectionSystem prefabCollectionSystem, ProjectM.UI.InventorySubMenu inventorySubMenu, System.Func`1<ProjectM.Network.NetworkId> getFromInventory, ProjectM.UISoundMapping soundMapping)

		if (constant1 == 0)
		endif
        
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> local5 = inventorySubMenu.InventorySelectionGroup
		ProjectM.UI.InventoryDragHelper/<>c__DisplayClass0_0 local6 = new ProjectM.UI.InventoryDragHelper/<>c__DisplayClass0_0()
		ulong local7 = 0

		local6..ctor()
		local6.inventorySelectionGroup = local5
		local6.getFromInventory = getFromInventory
		local6.entityManager = entityManager
		local6.soundMapping = 0
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> local8 = local6.inventorySelectionGroup
		System.Action`2<System.Int32,UnityEngine.EventSystems.PointerEventData> local9 = new System.Action`2<System.Int32,UnityEngine.EventSystems.PointerEventData>()

		local9..ctor(local6, {'<SetupInventoryBeginDrag>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventoryDragHelper
	static System.Void SetupServantInventorySubMenu(Unity.Entities.EntityManager entityManager, ProjectM.PrefabCollectionSystem prefabCollectionSystem, ProjectM.UI.ServantInventorySubMenu inventorySubMenu, Unity.Entities.Entity menuEntity, System.Func`2<Unity.Entities.Entity,Unity.Entities.Entity> getServantTarget, System.Func`2<Unity.Entities.Entity,ProjectM.Network.NetworkId> getFromInventory, ProjectM.UISoundMapping soundMapping)

		Unity.Entities.Entity local7 = .Invoke(menuEntity) //(T arg)
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> local8 = inventorySubMenu.InventorySelectionGroup
		ProjectM.UI.InventoryDragHelper/<>c__DisplayClass1_0 local9 = new ProjectM.UI.InventoryDragHelper/<>c__DisplayClass1_0()
		ulong local10 = 0

		local9..ctor()
		local9.inventorySelectionGroup = local8
		local9.getFromInventory = 0
		local9.entityManager = entityManager
		local9.soundMapping = 0
		local9.menuEntity = menuEntity
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> local11 = local9.inventorySelectionGroup
		System.Action`2<System.Int32,UnityEngine.EventSystems.PointerEventData> local12 = new System.Action`2<System.Int32,UnityEngine.EventSystems.PointerEventData>()

		local12..ctor(local9, {'<SetupServantInventoryBeginDrag>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)


