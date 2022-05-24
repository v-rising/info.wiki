Type: FeedableInventoryComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.FeedableInventoryComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.WeakAssetReference`1<ProjectM.InventoryComponent> networkedInventory = this.NetworkedInventory
		ulong local5 = 0

		ProjectM.PrefabGUID prefabGUID = networkedInventory.GetPrefabGUID()
		ProjectM.WeakAssetReference`1<ProjectM.ItemDataComponent> requiredItem = this.RequiredItem

		ProjectM.PrefabGUID prefabGUID2 = requiredItem.GetPrefabGUID()
		System.Single damageTickTime = this.DamageTickTime
		System.Single timePerFeed = this.TimePerFeed
		damageTickTime = local12

		System.Boolean boolean = .AddComponentData<ProjectM.FeedableInventory>(entity, local5) //(Entity entity, T componentData)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.FeedableInventoryComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.FeedableInventory>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.FeedableInventoryComponent
	System.Void .ctor()
		this.TimePerFeed = 1800
		this.DamageTickTime = 5
		this.DamageTickPercentage = 2.5

		base..ctor()
		return


