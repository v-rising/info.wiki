Type: ProjectM.Gameplay.Scripting.BloodBuff_Warrior_PhysicalBonus_DataShared:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: MinWeaponPowerIncrease
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: False

	Field: MaxWeaponPowerIncrease
		Type: System.Single
		Offset in Defining Type: 0x4
		Has Default: False

	Field: RequiredBloodPercentage
		Type: System.Single
		Offset in Defining Type: 0x8
		Has Default: False

	Field: BonusDamageType
		Type: ProjectM.DealDamageParameters
		Offset in Defining Type: 0xC
		Has Default: False

	Field: OnDamageDealtListener
		Type: ProjectM.Scripting.ListenerId
		Offset in Defining Type: 0x7C
		Has Default: False
