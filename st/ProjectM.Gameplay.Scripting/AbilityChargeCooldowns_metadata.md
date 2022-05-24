Type: ProjectM.Gameplay.Scripting.AbilityChargeCooldowns:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IBufferElementData

	Field: ExpectedAbility
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x0
		Has Default: False

	Field: AbilitySlotIndex
		Type: System.Int32
		Offset in Defining Type: 0x4
		Has Default: False

	Field: Cooldown
		Type: System.Single
		Offset in Defining Type: 0x8
		Has Default: False

	Field: CurrentCooldown
		Type: System.Single
		Offset in Defining Type: 0xC
		Has Default: False

	Field: ConsumeWhenInterrupted
		Type: System.Boolean
		Offset in Defining Type: 0x10
		Has Default: False

	Field: ResetOnAbilityAnySlotUse
		Type: System.Boolean
		Offset in Defining Type: 0x11
		Has Default: False
