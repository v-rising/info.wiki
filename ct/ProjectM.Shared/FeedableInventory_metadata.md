Type: ProjectM.FeedableInventory:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: FeedableInventoryEntity
		Type: ProjectM.NetworkedEntity
		Offset in Defining Type: 0x0
		Has Default: False

	Field: InventoryPrefabGuid
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0xC
		Has Default: False

	Field: RequiredItemType
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x10
		Has Default: False

	Field: IsActive
		Type: System.Boolean
		Offset in Defining Type: 0x14
		Has Default: False

	Field: IsFed
		Type: System.Boolean
		Offset in Defining Type: 0x15
		Has Default: False

	Field: FeedTime
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: FeedProgressTime
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: DamageTickDuration
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: DamageTickTime
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: DamageTickPercentage
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: HealthRegenModifier
		Type: ProjectM.ModificationId
		Offset in Defining Type: 0x2C
		Has Default: False
