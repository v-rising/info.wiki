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
		File Offset 0x0225DF60
		Ram Offset 0x18225f160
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
		File Offset 0x0225E070
		Ram Offset 0x18225f270
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0225E0D0
		Ram Offset 0x18225f2d0
		Virtual Method Slot: 65535
