Type: <>c__DisplayClass5_0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventoryDragHelper/<>c__DisplayClass5_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventoryDragHelper/<>c__DisplayClass5_0
	System.Void <SetupEquipmentSlotEndDrag>b__0(System.Int32 itemIndex)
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

		            [instruction error - managed method being called is null]

		            if (boolean3 != False)
		                Unity.Entities.EntityManager entityManager = this.entityManager

		                ProjectM.InventoryUtilities_Events.SendTryTransferEquipment()
		            endif
                    
		            return
		        endif
                
		        ProjectM.PrefabCollectionSystem prefabCollectionSystem = this.prefabCollectionSystem

		        Unity.Entities.Entity item = .Item
		        Unity.Entities.EntityManager entityManager2 = this.entityManager

		        System.Boolean boolean4 = EntityManagerExtensions.TryGetComponentData<ProjectM.EquippableData>()

		        if (boolean4 != False)
		            Unity.Entities.EntityManager entityManager3 = this.entityManager

		            System.Boolean isInventoryEquipped = ProjectM.EquipmentTypeExtensions.IsInventoryEquipped()

		            ProjectM.InventoryUtilities_Events.SendTryEquipItemFromInventory()
		            ProjectM.UISoundMapping soundMapping = this.soundMapping
		            Unity.Entities.EntityManager entityManager4 = this.entityManager

		            ProjectM.Audio.UIAudio.Play(entityManager4, soundMapping, 502) //(EntityManager entityManager, UISoundMapping soundMapping, UISoundType soundType)
		            return
		            throw new System.NullReferenceException()


