Type: ProjectM.Sequencer.SequenceGraphNode_GetModelScaleFromEntity:
	Base Class: 
		ProjectM.Sequencer.SequenceGraphNode

	Interfaces:

	Field: _Bone
		Type: Stunlock.Sequencer.HybridBoneEnum
		Offset in Defining Type: 0x38
		Has Default: False

	Method: get_Bone:
		Accessibility: Public
		Return Type: Stunlock.Sequencer.HybridBoneEnum
		File Offset 0x00C944C0
		Ram Offset 0x180c956c0
		Virtual Method Slot: 65535

	Method: set_Bone:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C94920
		Ram Offset 0x180c95b20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Stunlock.Sequencer.HybridBoneEnum
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.GraphFunction
		File Offset 0x00DAC240
		Ram Offset 0x180dad440
		Virtual Method Slot: 4

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0366A390
		Ram Offset 0x18366b590
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0366A2F0
		Ram Offset 0x18366b4f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: UnityEngine.Vector2
			Default Value: 
	Method: ValidSocketInTypes:
		Accessibility: Public
		Return Type: Stunlock.Sequencer.BlackboardRegisterType[]
		File Offset 0x0366A290
		Ram Offset 0x18366b490
		Virtual Method Slot: 9

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: CalculateOutSocketTypes:
		Accessibility: Family
		Return Type: System.Boolean
		File Offset 0x0366A130
		Ram Offset 0x18366b330
		Virtual Method Slot: 12

		Parameter 0:
			Name: socketTypes
			Type: Stunlock.Sequencer.BlackboardRegisterType[]
			Default Value: 
		Parameter 1:
			Name: changedSockets
			Type: System.Collections.Generic.List`1<System.String>
			Default Value: 