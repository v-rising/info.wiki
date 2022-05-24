Type: ProjectM.Gameplay.Scripting.Script_Wounded_DataShared:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: OnDamageTakenListener
		Type: ProjectM.Scripting.ListenerId
		Offset in Defining Type: 0x0
		Has Default: False

	Field: WoundedSequenceState
		Type: ProjectM.SequenceState
		Offset in Defining Type: 0x8
		Has Default: False

	Field: KnockbackModification
		Type: ProjectM.ModificationId
		Offset in Defining Type: 0x10
		Has Default: False

	Field: IsWounded
		Type: System.Boolean
		Offset in Defining Type: 0x14
		Has Default: False
