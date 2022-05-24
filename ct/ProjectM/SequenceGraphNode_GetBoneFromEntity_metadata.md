Type: ProjectM.Sequencer.SequenceGraphNode_GetBoneFromEntity:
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
		File Offset 0x00DADDC0
		Ram Offset 0x180daefc0
		Virtual Method Slot: 4

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03669300
		Ram Offset 0x18366a500
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03669260
		Ram Offset 0x18366a460
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: UnityEngine.Vector2
			Default Value: 
	Method: ValidSocketInTypes:
		Accessibility: Public
		Return Type: Stunlock.Sequencer.BlackboardRegisterType[]
		File Offset 0x03669200
		Ram Offset 0x18366a400
		Virtual Method Slot: 9

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: CalculateOutSocketTypes:
		Accessibility: Family
		Return Type: System.Boolean
		File Offset 0x03668FF0
		Ram Offset 0x18366a1f0
		Virtual Method Slot: 12

		Parameter 0:
			Name: socketTypes
			Type: Stunlock.Sequencer.BlackboardRegisterType[]
			Default Value: 
		Parameter 1:
			Name: changedSockets
			Type: System.Collections.Generic.List`1<System.String>
			Default Value: 