Type: Stunlock.Sequencer.EventStruct:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: StartTime
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: False

	Field: NodeTime
		Type: System.Single
		Offset in Defining Type: 0x4
		Has Default: False

	Field: PlaybackSpeed
		Type: System.Single
		Offset in Defining Type: 0x8
		Has Default: False

	Field: LastFrameRun
		Type: System.Int32
		Offset in Defining Type: 0xC
		Has Default: False

	Field: CurrentLoop
		Type: System.Int32
		Offset in Defining Type: 0x10
		Has Default: False

	Field: LastOutputIndex
		Type: System.Int32
		Offset in Defining Type: 0x14
		Has Default: False

	Field: State
		Type: Stunlock.Sequencer.EventStateEnum
		Offset in Defining Type: 0x18
		Has Default: False

	Field: StartedThisFrame
		Type: System.Boolean
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: DurationParameter
		Type: Stunlock.Sequencer.BlackboardParameterRuntime
		Offset in Defining Type: 0x20
		Has Default: False

	Field: PlayInFlyMode
		Type: System.Boolean
		Offset in Defining Type: 0x24
		Has Default: False

	Field: IsInfiniteDuration
		Type: System.Boolean
		Offset in Defining Type: 0x25
		Has Default: False

	Method: RanLastFrame:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x048F1270
		Ram Offset 0x1848f1e70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: currentFrame
			Type: System.Int32
			Default Value: 
	Method: GetScaledDuration:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x048F1220
		Ram Offset 0x1848f1e20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: blackboard
			Type: Stunlock.Sequencer.Blackboard
			Default Value: 