Type: ProjectM.Sequencer.SequenceEditorNode_FlowNode:
	Base Class: 
		ProjectM.Sequencer.SequenceEditorNode

	Interfaces:

	Field: _SpeedMode
		Type: Stunlock.Sequencer.FlowNodeSpeedMode
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _SpeedParameter
		Type: ProjectM.Sequencer.BlackboardParameterValue
		Offset in Defining Type: 0x70
		Has Default: False

	Field: _FlowType
		Type: Stunlock.Sequencer.FlowTypeEnum
		Offset in Defining Type: 0x88
		Has Default: False

	Field: _PlayMode
		Type: Stunlock.Sequencer.PlayModeEnum
		Offset in Defining Type: 0x89
		Has Default: False

	Field: _Repeats
		Type: System.Int32
		Offset in Defining Type: 0x8C
		Has Default: False

	Field: _RepeatsParameter
		Type: ProjectM.Sequencer.BlackboardParameterValue
		Offset in Defining Type: 0x90
		Has Default: False

	Field: _Expanded
		Type: System.Boolean
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: _Speed
		Type: System.Single
		Offset in Defining Type: 0xAC
		Has Default: False

	Field: _ChildNodes
		Type: System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode>
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: _ConditionsMatch
		Type: Stunlock.Sequencer.ConditionsEvaluationMode
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: _Conditions
		Type: System.Collections.Generic.List`1<ProjectM.Sequencer.ConditionItem>
		Offset in Defining Type: 0xC0
		Has Default: False

	Method: get_CurrentVersion:
		Accessibility: Family
		Return Type: System.Int32
		File Offset 0x00CC6090
		Ram Offset 0x180cc7290
		Virtual Method Slot: 4

	Method: get_ExtendedName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0365AA70
		Ram Offset 0x18365bc70
		Virtual Method Slot: 5

	Method: get_IconClass:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0365ABD0
		Ram Offset 0x18365bdd0
		Virtual Method Slot: 6

	Method: get_ChildCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0365AA30
		Ram Offset 0x18365bc30
		Virtual Method Slot: 65535

	Method: get_HasChildren:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0365AB80
		Ram Offset 0x18365bd80
		Virtual Method Slot: 65535

	Method: get_ChildNodes:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode>
		File Offset 0x00C87A30
		Ram Offset 0x180c88c30
		Virtual Method Slot: 65535

	Method: get_FlowType:
		Accessibility: Public
		Return Type: Stunlock.Sequencer.FlowTypeEnum
		File Offset 0x00F63320
		Ram Offset 0x180f64520
		Virtual Method Slot: 65535

	Method: set_FlowType:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00F63670
		Ram Offset 0x180f64870
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Stunlock.Sequencer.FlowTypeEnum
			Default Value: 
	Method: get_PlayMode:
		Accessibility: Public
		Return Type: Stunlock.Sequencer.PlayModeEnum
		File Offset 0x02B0DDE0
		Ram Offset 0x182b0efe0
		Virtual Method Slot: 65535

	Method: set_PlayMode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0365AC50
		Ram Offset 0x18365be50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Stunlock.Sequencer.PlayModeEnum
			Default Value: 
	Method: get_Repeats:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0137CBD0
		Ram Offset 0x18137ddd0
		Virtual Method Slot: 65535

	Method: set_Repeats:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0365AC80
		Ram Offset 0x18365be80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_Speed:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x02B0DD20
		Ram Offset 0x182b0ef20
		Virtual Method Slot: 65535

	Method: set_Speed:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0365ACB0
		Ram Offset 0x18365beb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: get_Expanded:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02B0DED0
		Ram Offset 0x182b0f0d0
		Virtual Method Slot: 65535

	Method: set_Expanded:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0365AC40
		Ram Offset 0x18365be40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_EvaluationMode:
		Accessibility: Public
		Return Type: Stunlock.Sequencer.ConditionsEvaluationMode
		File Offset 0x02F988E0
		Ram Offset 0x182f99ae0
		Virtual Method Slot: 65535

	Method: get_Conditions:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.Sequencer.ConditionItem>
		File Offset 0x00C862D0
		Ram Offset 0x180c874d0
		Virtual Method Slot: 65535

	Method: get_SpeedParameter:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x0365AC20
		Ram Offset 0x18365be20
		Virtual Method Slot: 65535

	Method: set_SpeedParameter:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0365AC90
		Ram Offset 0x18365be90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_RepeatsParameter:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x0365AC00
		Ram Offset 0x18365be00
		Virtual Method Slot: 65535

	Method: set_RepeatsParameter:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0365AC60
		Ram Offset 0x18365be60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_SpeedMode:
		Accessibility: Public
		Return Type: Stunlock.Sequencer.FlowNodeSpeedMode
		File Offset 0x00C76AA0
		Ram Offset 0x180c77ca0
		Virtual Method Slot: 65535

	Method: set_SpeedMode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D27710
		Ram Offset 0x180d28910
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Stunlock.Sequencer.FlowNodeSpeedMode
			Default Value: 
	Method: GetSpeedInHiearchy:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x03659F80
		Ram Offset 0x18365b180
		Virtual Method Slot: 65535

	Method: GetDuration:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x03659C20
		Ram Offset 0x18365ae20
		Virtual Method Slot: 8

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0365A580
		Ram Offset 0x18365b780
		Virtual Method Slot: 11

	Method: AddChild:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03659740
		Ram Offset 0x18365a940
		Virtual Method Slot: 65535

		Parameter 0:
			Name: node
			Type: ProjectM.Sequencer.SequenceEditorNode
			Default Value: 
	Method: IsInfiniteDuration:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0365A150
		Ram Offset 0x18365b350
		Virtual Method Slot: 9

	Method: AddChildBefore:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03659690
		Ram Offset 0x18365a890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: node
			Type: ProjectM.Sequencer.SequenceEditorNode
			Default Value: 
		Parameter 1:
			Name: referenceNode
			Type: ProjectM.Sequencer.SequenceEditorNode
			Default Value: 
	Method: AddChildAfter:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036595E0
		Ram Offset 0x18365a7e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: node
			Type: ProjectM.Sequencer.SequenceEditorNode
			Default Value: 
		Parameter 1:
			Name: referenceNode
			Type: ProjectM.Sequencer.SequenceEditorNode
			Default Value: 
	Method: InsertChild:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0365A020
		Ram Offset 0x18365b220
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: node
			Type: ProjectM.Sequencer.SequenceEditorNode
			Default Value: 
	Method: RemoveChildAt:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0365A6B0
		Ram Offset 0x18365b8b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: GetChildIndex:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x036599C0
		Ram Offset 0x18365abc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: node
			Type: ProjectM.Sequencer.SequenceEditorNode
			Default Value: 
	Method: GetMaxChildIndex:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x03659F30
		Ram Offset 0x18365b130
		Virtual Method Slot: 65535

	Method: GetChildAtIndex:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.SequenceEditorNode
		File Offset 0x036598F0
		Ram Offset 0x18365aaf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: RemoveChild:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0365A730
		Ram Offset 0x18365b930
		Virtual Method Slot: 65535

		Parameter 0:
			Name: node
			Type: ProjectM.Sequencer.SequenceEditorNode
			Default Value: 
	Method: ClearChildren:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03659860
		Ram Offset 0x18365aa60
		Virtual Method Slot: 65535

	Method: FirstChild:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.SequenceEditorNode
		File Offset 0x036598B0
		Ram Offset 0x18365aab0
		Virtual Method Slot: 65535

	Method: LastChild:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.SequenceEditorNode
		File Offset 0x0365A540
		Ram Offset 0x18365b740
		Virtual Method Slot: 65535

	Method: IsNodeInChildStructure:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0365A320
		Ram Offset 0x18365b520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: node
			Type: ProjectM.Sequencer.SequenceEditorNode
			Default Value: 
	Method: ValidateVersion:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0365A800
		Ram Offset 0x18365ba00
		Virtual Method Slot: 13

	Method: GetChildNodes:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode>
		File Offset 0x03659A20
		Ram Offset 0x18365ac20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: startIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: endIndex
			Type: System.Int32
			Default Value: 
	Method: OnVersionChanged:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0365A640
		Ram Offset 0x18365b840
		Virtual Method Slot: 12

		Parameter 0:
			Name: previousVersion
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: newVersion
			Type: System.Int32
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0365A9D0
		Ram Offset 0x18365bbd0
		Virtual Method Slot: 65535
