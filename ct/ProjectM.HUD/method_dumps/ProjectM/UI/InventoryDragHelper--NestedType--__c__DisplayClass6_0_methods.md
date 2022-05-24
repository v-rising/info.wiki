Type: <>c__DisplayClass6_0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventoryDragHelper/<>c__DisplayClass6_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventoryDragHelper/<>c__DisplayClass6_0
	System.Void <SetupServantEquipmentSlotEndDrag>b__0(System.Int32 itemIndex)
		ulong local3 = 0

		System.Boolean boolean = ProjectM.UI.StunDragData.TryGetData<ProjectM.UI.InventoryDragData>()

		if (boolean == False)

		    System.Boolean boolean2 = ProjectM.UI.StunDragData.TryGetData<ProjectM.UI.EquipmentDragData>()

		    if (boolean2 != False)
		        ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> selectionGroup = this.selectionGroup

		        System.Boolean boolean3 = selectionGroup.TryGetEntry()

		        if (boolean3 != False)
		            ulong local9 = 0

		            [instruction error - managed method being called is null]
		            ulong local10 = 0

		            [instruction error - managed method being called is null]

		            if (boolean3 != False)
		                ulong local11 = 0
		                Unity.Entities.Entity servantEntity = this.servantEntity
		                Unity.Entities.EntityManager entityManager = this.entityManager

		                ProjectM.InventoryUtilities_Events.SendTryTransferEquipment(entityManager, servantEntity, local10, local11) //(EntityManager entityManager, Entity toEntity, EquipmentType equipmentType, Boolean fromServant)
		            endif
                    
		            return
		        endif
                
		        ProjectM.PrefabCollectionSystem prefabCollectionSystem = this.prefabCollectionSystem

		        Unity.Entities.Entity item = .Item
		        Unity.Entities.EntityManager entityManager2 = this.entityManager

		        System.Boolean boolean4 = EntityManagerExtensions.TryGetComponentData<ProjectM.EquippableData>()

		        if (boolean4 != False)
		            Unity.Entities.EntityDataAccess* local21 = entityManager2.m_EntityDataAccess
		            Unity.Entities.EntityManager entityManager3 = this.entityManager

		            ProjectM.InventoryUtilities_Events.SendTryEquipServantItemFromInventory()
		            ProjectM.UISoundMapping soundMapping = this.soundMapping
		            Unity.Entities.EntityManager entityManager4 = this.entityManager

		            ProjectM.Audio.UIAudio.Play(entityManager4, soundMapping, 502) //(EntityManager entityManager, UISoundMapping soundMapping, UISoundType soundType)
		            throw new System.NullReferenceException()


