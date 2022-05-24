Type: ProjectM.EditableTileModel_Client:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Nested Types:
		ProjectM.EditableTileModel_Client/EditOptions

	Field: CurrentEditOptions
		Type: ProjectM.EditableTileModel_Client/EditOptions
		Offset in Defining Type: 0x0
		Has Default: False

	Field: IsHovered
		Type: System.Boolean
		Offset in Defining Type: 0x4
		Has Default: False

	Field: EffectTarget
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x8
		Has Default: False

	Field: ActiveEffectTarget
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x10
		Has Default: False

	Field: EditedSequence
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0x18
		Has Default: False

	Field: HoveredCanBeEditedSequence
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: HoveredOnlyDismantleSequence
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0x20
		Has Default: False

	Field: HoveredBlockedSequence
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0x24
		Has Default: False

	Field: DismantlingSequence
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0x28
		Has Default: False

	Field: RepairingSequence
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: EditedSequenceState
		Type: ProjectM.SequenceState
		Offset in Defining Type: 0x30
		Has Default: False

	Field: HoveredSequenceState
		Type: ProjectM.SequenceState
		Offset in Defining Type: 0x38
		Has Default: False

	Field: DismantlingSequenceState
		Type: ProjectM.SequenceState
		Offset in Defining Type: 0x40
		Has Default: False

	Field: RepairingSequenceState
		Type: ProjectM.SequenceState
		Offset in Defining Type: 0x48
		Has Default: False
