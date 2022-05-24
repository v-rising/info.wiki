Type: ProjectM.ApplyBuffOnGameplayEvent:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IBufferElementData

	Field: EventIdIndex
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: EventIdCount
		Type: System.Int32
		Offset in Defining Type: 0x4
		Has Default: False

	Field: BuffTarget
		Type: ProjectM.ApplyBuffTarget
		Offset in Defining Type: 0x8
		Has Default: False

	Field: SpellTarget
		Type: ProjectM.SetSpellTarget
		Offset in Defining Type: 0xC
		Has Default: False

	Field: EntityOwner
		Type: ProjectM.SetEntityOwner
		Offset in Defining Type: 0x10
		Has Default: False

	Field: OverrideDuration
		Type: System.Nullable`1<System.Single>
		Offset in Defining Type: 0x14
		Has Default: False

	Field: ConditionIndex
		Type: System.Int32
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: Stacks
		Type: System.Byte
		Offset in Defining Type: 0x20
		Has Default: False
