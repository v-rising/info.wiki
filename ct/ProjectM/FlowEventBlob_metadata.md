Type: Stunlock.Sequencer.FlowEventBlob:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: SpeedParameter
		Type: Stunlock.Sequencer.BlackboardParameterRuntime
		Offset in Defining Type: 0x0
		Has Default: False

	Field: RepeatsParameter
		Type: Stunlock.Sequencer.BlackboardParameterRuntime
		Offset in Defining Type: 0x4
		Has Default: False

	Field: FlowType
		Type: Stunlock.Sequencer.FlowTypeEnum
		Offset in Defining Type: 0x8
		Has Default: False

	Field: PlayMode
		Type: Stunlock.Sequencer.PlayModeEnum
		Offset in Defining Type: 0x9
		Has Default: False

	Field: SpeedMode
		Type: Stunlock.Sequencer.FlowNodeSpeedMode
		Offset in Defining Type: 0xA
		Has Default: False

	Field: ConditionsEvaluationMode
		Type: Stunlock.Sequencer.ConditionsEvaluationMode
		Offset in Defining Type: 0xB
		Has Default: False

	Field: ChildStartIndex
		Type: System.UInt16
		Offset in Defining Type: 0xC
		Has Default: False

	Field: ChildCount
		Type: System.UInt16
		Offset in Defining Type: 0xE
		Has Default: False

	Field: Speed
		Type: System.Single
		Offset in Defining Type: 0x10
		Has Default: False

	Field: Conditions
		Type: Unity.Entities.BlobArray`1<Stunlock.Sequencer.ConditionNew>
		Offset in Defining Type: 0x14
		Has Default: False

	Method: GetLocalRepeats:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x02261910
		Ram Offset 0x182262b10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: flowEventBlog
			Type: Stunlock.Sequencer.FlowEventBlob
			Default Value: 
		Parameter 1:
			Name: blackboard
			Type: Stunlock.Sequencer.Blackboard
			Default Value: 