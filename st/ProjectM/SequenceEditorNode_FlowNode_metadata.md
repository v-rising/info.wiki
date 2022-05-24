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
		File Offset 0x000CA8F0
		Ram Offset 0x1800cb4f0
		Virtual Method Slot: 4

	Method: get_ExtendedName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04CB71B0
		Ram Offset 0x184cb7db0
		Virtual Method Slot: 5

	Method: get_IconClass:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04CB7310
		Ram Offset 0x184cb7f10
		Virtual Method Slot: 6

	Method: get_ChildCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x04CB7170
		Ram Offset 0x184cb7d70
		Virtual Method Slot: 65535

	Method: get_HasChildren:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04CB72C0
		Ram Offset 0x184cb7ec0
		Virtual Method Slot: 65535

	Method: get_ChildNodes:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode>
		File Offset 0x00CD07C0
		Ram Offset 0x180cd13c0
		Virtual Method Slot: 65535

	Method: get_FlowType:
		Accessibility: Public
		Return Type: Stunlock.Sequencer.FlowTypeEnum
		File Offset 0x00E0ECA0
		Ram Offset 0x180e0f8a0
		Virtual Method Slot: 65535

	Method: set_FlowType:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02732A00
		Ram Offset 0x182733600
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Stunlock.Sequencer.FlowTypeEnum
			Default Value: 
	Method: get_PlayMode:
		Accessibility: Public
		Return Type: Stunlock.Sequencer.PlayModeEnum
		File Offset 0x011DCD00
		Ram Offset 0x1811dd900
		Virtual Method Slot: 65535

	Method: set_PlayMode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB7390
		Ram Offset 0x184cb7f90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Stunlock.Sequencer.PlayModeEnum
			Default Value: 
	Method: get_Repeats:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x044E2080
		Ram Offset 0x1844e2c80
		Virtual Method Slot: 65535

	Method: set_Repeats:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB73C0
		Ram Offset 0x184cb7fc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_Speed:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x011DCC40
		Ram Offset 0x1811dd840
		Virtual Method Slot: 65535

	Method: set_Speed:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02D27D70
		Ram Offset 0x182d28970
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: get_Expanded:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x011DCDF0
		Ram Offset 0x1811dd9f0
		Virtual Method Slot: 65535

	Method: set_Expanded:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB7380
		Ram Offset 0x184cb7f80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_EvaluationMode:
		Accessibility: Public
		Return Type: Stunlock.Sequencer.ConditionsEvaluationMode
		File Offset 0x02D12660
		Ram Offset 0x182d13260
		Virtual Method Slot: 65535

	Method: get_Conditions:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.Sequencer.ConditionItem>
		File Offset 0x00CD07B0
		Ram Offset 0x180cd13b0
		Virtual Method Slot: 65535

	Method: get_SpeedParameter:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x04CB7360
		Ram Offset 0x184cb7f60
		Virtual Method Slot: 65535

	Method: set_SpeedParameter:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB73D0
		Ram Offset 0x184cb7fd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_RepeatsParameter:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterValue
		File Offset 0x04CB7340
		Ram Offset 0x184cb7f40
		Virtual Method Slot: 65535

	Method: set_RepeatsParameter:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB73A0
		Ram Offset 0x184cb7fa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.BlackboardParameterValue
			Default Value: 
	Method: get_SpeedMode:
		Accessibility: Public
		Return Type: Stunlock.Sequencer.FlowNodeSpeedMode
		File Offset 0x019E3650
		Ram Offset 0x1819e4250
		Virtual Method Slot: 65535

	Method: set_SpeedMode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01EBFDD0
		Ram Offset 0x181ec09d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Stunlock.Sequencer.FlowNodeSpeedMode
			Default Value: 
	Method: GetSpeedInHiearchy:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x04CB66C0
		Ram Offset 0x184cb72c0
		Virtual Method Slot: 65535

	Method: GetDuration:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x04CB6360
		Ram Offset 0x184cb6f60
		Virtual Method Slot: 8

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04CB6CC0
		Ram Offset 0x184cb78c0
		Virtual Method Slot: 11

	Method: AddChild:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB5E80
		Ram Offset 0x184cb6a80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: node
			Type: ProjectM.Sequencer.SequenceEditorNode
			Default Value: 
	Method: IsInfiniteDuration:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04CB6890
		Ram Offset 0x184cb7490
		Virtual Method Slot: 9

	Method: AddChildBefore:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB5DD0
		Ram Offset 0x184cb69d0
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
		File Offset 0x04CB5D20
		Ram Offset 0x184cb6920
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
		File Offset 0x04CB6760
		Ram Offset 0x184cb7360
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
		File Offset 0x04CB6DF0
		Ram Offset 0x184cb79f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: GetChildIndex:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x04CB6100
		Ram Offset 0x184cb6d00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: node
			Type: ProjectM.Sequencer.SequenceEditorNode
			Default Value: 
	Method: GetMaxChildIndex:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x04CB6670
		Ram Offset 0x184cb7270
		Virtual Method Slot: 65535

	Method: GetChildAtIndex:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.SequenceEditorNode
		File Offset 0x04CB6030
		Ram Offset 0x184cb6c30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: RemoveChild:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04CB6E70
		Ram Offset 0x184cb7a70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: node
			Type: ProjectM.Sequencer.SequenceEditorNode
			Default Value: 
	Method: ClearChildren:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB5FA0
		Ram Offset 0x184cb6ba0
		Virtual Method Slot: 65535

	Method: FirstChild:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.SequenceEditorNode
		File Offset 0x04CB5FF0
		Ram Offset 0x184cb6bf0
		Virtual Method Slot: 65535

	Method: LastChild:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.SequenceEditorNode
		File Offset 0x04CB6C80
		Ram Offset 0x184cb7880
		Virtual Method Slot: 65535

	Method: IsNodeInChildStructure:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04CB6A60
		Ram Offset 0x184cb7660
		Virtual Method Slot: 65535

		Parameter 0:
			Name: node
			Type: ProjectM.Sequencer.SequenceEditorNode
			Default Value: 
	Method: ValidateVersion:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB6F40
		Ram Offset 0x184cb7b40
		Virtual Method Slot: 13

	Method: GetChildNodes:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode>
		File Offset 0x04CB6160
		Ram Offset 0x184cb6d60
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
		File Offset 0x04CB6D80
		Ram Offset 0x184cb7980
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
		File Offset 0x04CB7110
		Ram Offset 0x184cb7d10
		Virtual Method Slot: 65535
