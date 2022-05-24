Type: ProjectM.Gameplay.Scripting.RingAoE_DataShared:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: RingSequence
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0x0
		Has Default: False

	Field: RingSequenceState
		Type: ProjectM.SequenceState
		Offset in Defining Type: 0x4
		Has Default: False

	Field: GameplayEventId
		Type: ProjectM.GameplayEventId
		Offset in Defining Type: 0xC
		Has Default: False

	Field: HitFilter
		Type: ProjectM.Scripting.HitFilter
		Offset in Defining Type: 0x14
		Has Default: False

	Field: StartRadius
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: EndRadius
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: Duration
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: RingThickness
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: TimeBetweenHits
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False
