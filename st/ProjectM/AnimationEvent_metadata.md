Type: ProjectM.Sequencer.AnimationEvent:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: NodeIndex
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: AnimationName
		Type: Unity.Collections.FixedString64
		Offset in Defining Type: 0x4
		Has Default: False

	Field: AnimationType
		Type: ProjectM.AnimationTypeEnum
		Offset in Defining Type: 0x44
		Has Default: False

	Field: AnimationScaleMode
		Type: ProjectM.AnimationScaleModeEnum
		Offset in Defining Type: 0x48
		Has Default: False

	Field: TargetParameter
		Type: Stunlock.Sequencer.BlackboardParameterRuntime
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: ImportanceParameter
		Type: Stunlock.Sequencer.BlackboardParameterRuntime
		Offset in Defining Type: 0x50
		Has Default: False

	Field: BlendInParameter
		Type: Stunlock.Sequencer.BlackboardParameterRuntime
		Offset in Defining Type: 0x54
		Has Default: False

	Field: BlendOutParameter
		Type: Stunlock.Sequencer.BlackboardParameterRuntime
		Offset in Defining Type: 0x58
		Has Default: False

	Field: BlendOutIfRunningParameter
		Type: Stunlock.Sequencer.BlackboardParameterRuntime
		Offset in Defining Type: 0x5C
		Has Default: False

	Field: ExitIfRunningParameter
		Type: Stunlock.Sequencer.BlackboardParameterRuntime
		Offset in Defining Type: 0x60
		Has Default: False

	Field: CanPlayMultipleTimes
		Type: System.Boolean
		Offset in Defining Type: 0x64
		Has Default: False

	Field: UseChestAimIk
		Type: System.Boolean
		Offset in Defining Type: 0x65
		Has Default: False
