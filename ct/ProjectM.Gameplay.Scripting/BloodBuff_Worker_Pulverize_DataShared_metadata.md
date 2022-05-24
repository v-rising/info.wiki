Type: ProjectM.Gameplay.Scripting.BloodBuff_Worker_Pulverize_DataShared:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: PulverizeBuff
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x0
		Has Default: False

	Field: RequiredBloodPercentage
		Type: System.Single
		Offset in Defining Type: 0x4
		Has Default: False

	Field: PulverizeChance
		Type: System.Single
		Offset in Defining Type: 0x8
		Has Default: False

	Field: PulverizeDamage
		Type: ProjectM.DealDamageParameters
		Offset in Defining Type: 0xC
		Has Default: False

	Field: SequenceGuid
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0x7C
		Has Default: False

	Field: SequenceState
		Type: ProjectM.SequenceState
		Offset in Defining Type: 0x80
		Has Default: False

	Field: OnDamageDealtListener
		Type: ProjectM.Scripting.ListenerId
		Offset in Defining Type: 0x88
		Has Default: False
