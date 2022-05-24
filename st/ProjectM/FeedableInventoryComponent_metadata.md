Type: ProjectM.FeedableInventoryComponent:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: NetworkedInventory
		Type: ProjectM.WeakAssetReference`1<ProjectM.InventoryComponent>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: RequiredItem
		Type: ProjectM.WeakAssetReference`1<ProjectM.ItemDataComponent>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: TimePerFeed
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: DamageTickTime
		Type: System.Single
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: DamageTickPercentage
		Type: System.Single
		Offset in Defining Type: 0x30
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048F4E50
		Ram Offset 0x1848f5a50
		Virtual Method Slot: 6

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: dstManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: GetRequiredNetworked:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048F4F60
		Ram Offset 0x1848f5b60
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048F4FC0
		Ram Offset 0x1848f5bc0
		Virtual Method Slot: 65535
