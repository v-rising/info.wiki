Type: ItemDataComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.ItemDataComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		ProjectM.PrefabGuidComponent component = base.GetComponent<ProjectM.PrefabGuidComponent>()
		ulong local5 = 0

		System.Boolean boolean = this.AddComponentData<ProjectM.InventoryItem>(entity, local5) //(Entity entity, T componentData)

		ProjectM.ConsumableComponent component2 = base.GetComponent<ProjectM.ConsumableComponent>()
		ulong local9 = 0
		ulong local10 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(component2, local10) //(Object x, Object y)

		if (boolean2 != False)

		    component2.Convert(entity, local9) //(Entity entity, EntityManager dstManager)
		endif
        

		ProjectM.EquippableComponent component3 = base.GetComponent<ProjectM.EquippableComponent>()
		ulong local14 = 0
		ulong local15 = 0

		System.Boolean boolean3 = UnityEngine.Object.op_Inequality(component3, local15) //(Object x, Object y)
		ulong local17 = 0

		if (boolean3 == False)
            goto INSN_182969E65
        endif
		System.Int32 2 = 2

		component3.Convert(entity, local14, conversionSystem) //(Entity entity, EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		INSN_182969E65:

		ProjectM.CastleBuilding.Items.ItemBuildingComponent component4 = base.GetComponent<ProjectM.CastleBuilding.Items.ItemBuildingComponent>()
		ulong local20 = 0

		System.Boolean boolean4 = UnityEngine.Object.op_Inequality(component4, local20) //(Object x, Object y)

		if (boolean4 == False)
            goto INSN_182969F03
        endif
		ProjectM.WeakAssetReference`1<ProjectM.BlueprintDataComponent> buildingPrefab = component4.BuildingPrefab

		ProjectM.PrefabGUID prefabGUID = buildingPrefab.GetPrefabGUID()
		System.Int32 local25 = prefabGUID.GuidHash

		System.Boolean boolean5 = buildingPrefab.AddComponentData<ProjectM.CastleBuilding.Items.ItemBuilding>()

		INSN_182969F03:
		this.ItemType = 3

		System.Int32 guidHash = component.GuidHash
		ProjectM.WeakAssetReference`1<ProjectM.PrefabGuidComponent> dropItem = this.DropItem

		ProjectM.PrefabGUID prefabGUID2 = dropItem.GetPrefabGUID()

		if (this.IsComplexItem == local17)
            goto INSN_182969F52
        endif

		INSN_182969F52:
		ulong local33 = 0

		[instruction error - managed method being called is null]
		ProjectM.WeakAssetReference`1<ProjectM.PrefabGuidComponent> dropItemArcPrefab = this.DropItemArcPrefab

		ProjectM.PrefabGUID prefabGUID3 = dropItemArcPrefab.GetPrefabGUID()

		System.Boolean boolean6 = dropItemArcPrefab.AddComponentData<ProjectM.ItemData>()

		System.Int32 guidHash2 = component.GuidHash

		GameDataConversionUtilities.RegisterDataEvent<ProjectM.ItemData>()
		ProjectM.ManagedItemData managedItemData = new ProjectM.ManagedItemData()

		managedItemData..ctor()

		UnityEngine.GameObject gameObject = base.gameObject

		System.String name = gameObject.name
		managedItemData.PrefabName = name
		UnityEngine.Sprite icon = this.Icon
		managedItemData.Icon = icon
		StunLocalization.LocalizationKey name2 = this.Name
		managedItemData.Name = name2
		ProjectM.UI.LocalizedStringBuilder descriptionBuilder = this.DescriptionBuilder

		UnityEngine.GameObject gameObject2 = base.gameObject

		ProjectM.UI.LocalizedStringBuilderBase localizedStringBuilderBase = this.Convert()
		managedItemData.Description = constant59

		System.Int32 guidHash3 = component.GuidHash

		GameDataConversionUtilities.RegisterManagedPrefabData<ProjectM.ManagedItemData>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ItemDataComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)



	Generated Pseudocode:

	Declaring Type: ProjectM.ItemDataComponent
	UnityEngine.Texture GetIcon()
		UnityEngine.Sprite icon = this.Icon
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(icon, local3) //(Object x, Object y)

		if (boolean != False)
		    UnityEngine.Sprite icon2 = this.Icon

		    UnityEngine.Texture2D texture = icon2.texture
		    return texture
		endif
        
		ulong local8 = 0
		return local8
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ItemDataComponent
	System.Void .ctor()
		this.MaxStacks = 50
		this.RemoveOnConsume = True
		this.SilverValue = 1

		base..ctor()
		return


