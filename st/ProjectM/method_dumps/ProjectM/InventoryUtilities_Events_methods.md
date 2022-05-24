Type: InventoryUtilities_Events


	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilities_Events
	static System.Void SendTryUseItem(Unity.Entities.EntityManager entityManager, System.Int32 slotIndex, Unity.Entities.Entity targetItem)

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.Network.NetworkId>()

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.UseItemEvent>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilities_Events
	static System.Void SendTryEquipItem(Unity.Entities.EntityManager entityManager, ProjectM.PrefabGUID itemId, System.Int32 slotIndex, System.Boolean isInventoryEquipped)

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.EquipItemEvent>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilities_Events
	static System.Void SendTryEquipServantItem(Unity.Entities.EntityManager entityManager, ProjectM.PrefabGUID itemId, Unity.Entities.Entity toEntity, System.Int32 slotIndex, System.Boolean isInventoryEquipped)

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.Network.NetworkId>()

		if (boolean != False)

		    Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.EquipServantItemEvent>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilities_Events
	static System.Void SendTryTransferEquipment(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity toEntity, ProjectM.EquipmentType equipmentType, System.Boolean fromServant)
		System.Int32 local4 = equipmentType.value__

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.Network.NetworkId>()

		if (boolean != False)
		    ulong local7 = 0

		    Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.EquipmentToEquipmentTransferEvent>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilities_Events
	static System.Void SendTryEquipItemFromInventory(Unity.Entities.EntityManager entityManager, ProjectM.PrefabGUID itemId, ProjectM.Network.NetworkId fromInventory, System.Int32 slotIndex, System.Boolean isInventoryEquipped)

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.EquipItemFromInventoryEvent>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilities_Events
	static System.Void SendTryEquipServantItemFromInventory(Unity.Entities.EntityManager entityManager, ProjectM.PrefabGUID itemId, Unity.Entities.Entity toEntity, ProjectM.Network.NetworkId fromInventory, System.Int32 slotIndex, System.Boolean isInventoryEquipped)

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.Network.NetworkId>()

		if (boolean != False)

		    Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.EquipServantItemFromInventoryEvent>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilities_Events
	static System.Void SendTryUnequipItem(Unity.Entities.EntityManager entityManager, ProjectM.EquipmentType equipmentType)
		System.Int32 local2 = equipmentType.value__

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.UnequipItemEvent>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilities_Events
	static System.Void SendTryUnequipItem(Unity.Entities.EntityManager entityManager, ProjectM.EquipmentType equipmentType, System.Int32 toSlotIndex, ProjectM.Network.NetworkId toInventory)
		System.Int32 local4 = equipmentType.value__

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.UnequipItemEvent>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilities_Events
	static System.Void SendTryUnequipServantItem(Unity.Entities.EntityManager entityManager, ProjectM.EquipmentType equipmentType, Unity.Entities.Entity fromEntity)
		System.Int32 local3 = equipmentType.value__

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.Network.NetworkId>()

		if (boolean != False)

		    Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.UnequipServantItemEvent>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilities_Events
	static System.Void SendTryUnequipServantItem(Unity.Entities.EntityManager entityManager, ProjectM.EquipmentType equipmentType, System.Int32 toSlotIndex, ProjectM.Network.NetworkId toInventory, Unity.Entities.Entity fromEntity)
		System.Int32 local5 = equipmentType.value__

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.Network.NetworkId>()

		if (boolean != False)

		    Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.UnequipServantItemEvent>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilities_Events
	static System.Void SendTryDropItem(Unity.Entities.EntityManager entityManager, System.Int32 slotIndex)

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.DropItemAtSlotEvent>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilities_Events
	static System.Void SendTryDropEquippedItem(Unity.Entities.EntityManager entityManager, ProjectM.EquipmentType equipmentType)
		System.Int32 local2 = equipmentType.value__

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.DropEquippedItemEvent>()
		return


