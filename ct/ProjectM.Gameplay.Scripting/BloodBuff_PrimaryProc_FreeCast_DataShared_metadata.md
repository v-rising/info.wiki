Type: ProjectM.Gameplay.Scripting.BloodBuff_PrimaryProc_FreeCast_DataShared:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: MinBonus
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: False

	Field: MaxBonus
		Type: System.Single
		Offset in Defining Type: 0x4
		Has Default: False

	Field: FreeCastBuff
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x8
		Has Default: False

	Field: RequiredBloodPercentage
		Type: System.Single
		Offset in Defining Type: 0xC
		Has Default: False

	Field: OnDamageDealtListener
		Type: ProjectM.Scripting.ListenerId
		Offset in Defining Type: 0x10
		Has Default: False
