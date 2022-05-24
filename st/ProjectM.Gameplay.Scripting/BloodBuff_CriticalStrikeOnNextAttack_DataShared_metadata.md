Type: ProjectM.Gameplay.Scripting.BloodBuff_CriticalStrikeOnNextAttack_DataShared:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: CriticalStrikeValue
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: False

	Field: PhysicalCriticalStrikeChanceModificationId
		Type: ProjectM.ModificationId
		Offset in Defining Type: 0x4
		Has Default: False

	Field: OnDamageDealtListener
		Type: ProjectM.Scripting.ListenerId
		Offset in Defining Type: 0x8
		Has Default: False
