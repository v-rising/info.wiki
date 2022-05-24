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
		File Offset 0x00109520
		Ram Offset 0x18010a120
		Virtual Method Slot: 65535

	Method: set_Bone:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x011282B0
		Ram Offset 0x181128eb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Stunlock.Sequencer.HybridBoneEnum
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.GraphFunction
		File Offset 0x0103C300
		Ram Offset 0x18103cf00
		Virtual Method Slot: 4

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CC69D0
		Ram Offset 0x184cc75d0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CC6930
		Ram Offset 0x184cc7530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: UnityEngine.Vector2
			Default Value: 
	Method: ValidSocketInTypes:
		Accessibility: Public
		Return Type: Stunlock.Sequencer.BlackboardRegisterType[]
		File Offset 0x04CC68D0
		Ram Offset 0x184cc74d0
		Virtual Method Slot: 9

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: CalculateOutSocketTypes:
		Accessibility: Family
		Return Type: System.Boolean
		File Offset 0x04CC6770
		Ram Offset 0x184cc7370
		Virtual Method Slot: 12

		Parameter 0:
			Name: socketTypes
			Type: Stunlock.Sequencer.BlackboardRegisterType[]
			Default Value: 
		Parameter 1:
			Name: changedSockets
			Type: System.Collections.Generic.List`1<System.String>
			Default Value: 