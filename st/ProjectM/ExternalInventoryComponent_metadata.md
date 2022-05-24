Type: ProjectM.ExternalInventoryComponent:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: Slots
		Type: System.Int32
		Offset in Defining Type: 0x18
		Has Default: False

	Field: StartInventoryItems
		Type: System.Collections.Generic.List`1<ProjectM.InventoryItem_Editor>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: RestrictedType
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x28
		Has Default: False

	Field: ExternalInventoryEntity
		Type: ProjectM.WeakAssetReference`1<ProjectM.InventoryComponent>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: RestrictedCategory
		Type: System.Int64
		Offset in Defining Type: 0x38
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048F2350
		Ram Offset 0x1848f2f50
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
		File Offset 0x048F2760
		Ram Offset 0x1848f3360
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: DoConvert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048F2520
		Ram Offset 0x1848f3120
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: dstManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: slots
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: externalInventoryPrefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 4:
			Name: startInventoryItems
			Type: System.Collections.Generic.List`1<ProjectM.InventoryItem_Editor>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048F27C0
		Ram Offset 0x1848f33c0
		Virtual Method Slot: 65535
