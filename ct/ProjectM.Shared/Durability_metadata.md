Type: ProjectM.Shared.Durability:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: Value
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: GlobalDealDamageFactor
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: False

	Field: MaxDurability
		Type: System.Single
		Offset in Defining Type: 0x4
		Has Default: False

	Static Field: GlobalTakeDamageFactor
		Type: System.Single
		Offset in Defining Type: 0x4
		Has Default: False

	Field: RepairRecipe
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x8
		Has Default: False

	Field: LossType
		Type: ProjectM.Shared.DurabilityLossType
		Offset in Defining Type: 0xC
		Has Default: False

	Field: TakeDamageDurabilityLossFactor
		Type: System.Single
		Offset in Defining Type: 0x10
		Has Default: False

	Field: DealDamageTypeModifiers
		Type: ProjectM.Shared.DurabilityDamageModifiers
		Offset in Defining Type: 0x14
		Has Default: False

	Field: IsBroken
		Type: System.Boolean
		Offset in Defining Type: 0x20
		Has Default: False

	Field: RepairSequence
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0x24
		Has Default: False

	Field: OneLevelFactor
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: TwoLevelFactor
		Type: System.Single
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: ThreeLevelFactor
		Type: System.Single
		Offset in Defining Type: 0x30
		Has Default: False

	Method: ApplyDurabilityChangeByDamageDealt:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B68E70
		Ram Offset 0x183b6a070
		Virtual Method Slot: 65535

		Parameter 0:
			Name: targetCategory
			Type: ProjectM.EntityCategory
			Default Value: 
		Parameter 1:
			Name: damageDealt
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: modifier
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: unitLevel
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: gearLevel
			Type: System.Single
			Default Value: 
		Parameter 5:
			Name: reducedDurabilityOnResourceDamageFactor
			Type: System.Single
			Default Value: 
	Method: ApplyDurabilityChangeByDamageTaken:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B68FF0
		Ram Offset 0x183b6a1f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: damageTaken
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: modifier
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: maxHealth
			Type: System.Single
			Default Value: 
	Method: ApplyDurabilityChangeBySpellUsed:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B690F0
		Ram Offset 0x183b6a2f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: spellCost
			Type: System.Single
			Default Value: 
	Method: GetRepairCostModifier:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x03B69170
		Ram Offset 0x183b6a370
		Virtual Method Slot: 65535

	Method: GetRepairCost:
		Accessibility: Public
		Return Type: Unity.Collections.NativeList`1<ProjectM.ItemRepairBuffer>
		File Offset 0x03B693E0
		Ram Offset 0x183b6a5e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: prefabLookupMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, Unity.Entities.Entity>
			Default Value: 
		Parameter 1:
			Name: getRepairCost
			Type: Unity.Entities.BufferFromEntity`1<ProjectM.ItemRepairBuffer>
			Default Value: 
		Parameter 2:
			Name: modifier
			Type: System.Single
			Default Value: 1
		Parameter 3:
			Name: floorResult
			Type: System.Boolean
			Default Value: True
	Method: GetRepairCost:
		Accessibility: Public
		Return Type: Unity.Collections.NativeList`1<ProjectM.ItemRepairBuffer>
		File Offset 0x03B691B0
		Ram Offset 0x183b6a3b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: prefabLookupMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, Unity.Entities.Entity>
			Default Value: 
		Parameter 1:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03B69630
		Ram Offset 0x183b6a830
		Virtual Method Slot: 65535
