Type: ProjectM.Sequencer.SequenceEditorNode:
	Base Class: 
		UnityEngine.ScriptableObject

	Interfaces:

	Nested Types:
		ProjectM.Sequencer.SequenceEditorNode/VoidDelegate

	Field: _Version
		Type: System.Int32
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _IsExposed
		Type: System.Boolean
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: _ExposeIdentifier
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <CurrentVersion>k__BackingField
		Type: System.Int32
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _Guid
		Type: System.String
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _Parent
		Type: ProjectM.Sequencer.SequenceEditorNode_FlowNode
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _Name
		Type: System.String
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _Enabled
		Type: System.Boolean
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _IsInfinite
		Type: System.Boolean
		Offset in Defining Type: 0x49
		Has Default: False

	Field: _Sequence
		Type: ProjectM.Sequencer.SequenceEditorObject
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _VisualElement
		Type: UnityEngine.UIElements.VisualElement
		Offset in Defining Type: 0x58
		Has Default: False

	Field: OnDoRedraw
		Type: ProjectM.Sequencer.SequenceEditorNode/VoidDelegate
		Offset in Defining Type: 0x60
		Has Default: False

	Method: get_CurrentVersion:
		Accessibility: Family
		Return Type: System.Int32
		File Offset 0x00BD09C0
		Ram Offset 0x180bd15c0
		Virtual Method Slot: 4

	Method: get_IsInfinite:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x019E3670
		Ram Offset 0x1819e4270
		Virtual Method Slot: 65535

	Method: get_IsExposed:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02382D20
		Ram Offset 0x182383920
		Virtual Method Slot: 65535

	Method: get_Guid:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x004BFA30
		Ram Offset 0x1804c0630
		Virtual Method Slot: 65535

	Method: set_Guid:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00879920
		Ram Offset 0x18087a520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_Parent:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.SequenceEditorNode_FlowNode
		File Offset 0x0077D9D0
		Ram Offset 0x18077e5d0
		Virtual Method Slot: 65535

	Method: set_Parent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00879910
		Ram Offset 0x18087a510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.SequenceEditorNode_FlowNode
			Default Value: 
	Method: get_Name:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0010D660
		Ram Offset 0x18010e260
		Virtual Method Slot: 65535

	Method: set_Name:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0087E930
		Ram Offset 0x18087f530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_ExposeIdentifier:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04CB9DF0
		Ram Offset 0x184cba9f0
		Virtual Method Slot: 65535

	Method: set_ExposeIdentifier:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00879280
		Ram Offset 0x180879e80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_RawExposeIdentifier:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00792F40
		Ram Offset 0x180793b40
		Virtual Method Slot: 65535

	Method: get_Enabled:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0082E730
		Ram Offset 0x18082f330
		Virtual Method Slot: 65535

	Method: set_Enabled:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x018BF050
		Ram Offset 0x1818bfc50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_Sequence:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.SequenceEditorObject
		File Offset 0x0010D690
		Ram Offset 0x18010e290
		Virtual Method Slot: 65535

	Method: set_Sequence:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0087E920
		Ram Offset 0x18087f520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.SequenceEditorObject
			Default Value: 
	Method: get_VisualElement:
		Accessibility: Public
		Return Type: UnityEngine.UIElements.VisualElement
		File Offset 0x0087E890
		Ram Offset 0x18087f490
		Virtual Method Slot: 65535

	Method: set_VisualElement:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0087E900
		Ram Offset 0x18087f500
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: UnityEngine.UIElements.VisualElement
			Default Value: 
	Method: add_OnDoRedraw:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB9CB0
		Ram Offset 0x184cba8b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.SequenceEditorNode/VoidDelegate
			Default Value: 
	Method: remove_OnDoRedraw:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB9F10
		Ram Offset 0x184cbab10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.SequenceEditorNode/VoidDelegate
			Default Value: 
	Method: get_ExtendedName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04CB9E30
		Ram Offset 0x184cbaa30
		Virtual Method Slot: 5

	Method: get_IconClass:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04CB9ED0
		Ram Offset 0x184cbaad0
		Virtual Method Slot: 6

	Method: get_UseParallelParentDuration:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x004B2990
		Ram Offset 0x1804b3590
		Virtual Method Slot: 7

	Method: IsUsingParallelParentDuration:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04CB8400
		Ram Offset 0x184cb9000
		Virtual Method Slot: 65535

	Method: Create:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB5B60
		Ram Offset 0x184cb6760
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: enabled
			Type: System.Boolean
			Default Value: True
	Method: InvokeOnDoRedraw:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04CB8230
		Ram Offset 0x184cb8e30
		Virtual Method Slot: 65535

	Method: CreateNewGuid:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB5AD0
		Ram Offset 0x184cb66d0
		Virtual Method Slot: 65535

	Method: GetDuration:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 8

	Method: IsInfiniteDuration:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x019E3670
		Ram Offset 0x1819e4270
		Virtual Method Slot: 9

	Method: GetNodeStatus:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.NodeStatus
		File Offset 0x0061B9F0
		Ram Offset 0x18061c5f0
		Virtual Method Slot: 10

	Method: GetPreviewDuration:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x04CB77E0
		Ram Offset 0x184cb83e0
		Virtual Method Slot: 65535

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 11

	Method: get_HasParent:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04CB9E70
		Ram Offset 0x184cbaa70
		Virtual Method Slot: 65535

	Method: get_EnabledInTree:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04CB9D50
		Ram Offset 0x184cba950
		Virtual Method Slot: 65535

	Method: get_Level:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x04CB9F00
		Ram Offset 0x184cbab00
		Virtual Method Slot: 65535

	Method: GetLevel:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x04CB76B0
		Ram Offset 0x184cb82b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: level
			Type: System.Int32
			Default Value: 0
	Method: RemoveFromHierarchy:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04CB8C30
		Ram Offset 0x184cb9830
		Virtual Method Slot: 65535

	Method: OnVersionChanged:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 12

		Parameter 0:
			Name: previousVersion
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: newVersion
			Type: System.Int32
			Default Value: 
	Method: ValidateVersion:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB9810
		Ram Offset 0x184cba410
		Virtual Method Slot: 13

	Method: IsSelfOrDecendantOf:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04CB8300
		Ram Offset 0x184cb8f00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: node
			Type: ProjectM.Sequencer.SequenceEditorNode
			Default Value: 
	Method: IsDecendantOf:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04CB8250
		Ram Offset 0x184cb8e50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: node
			Type: ProjectM.Sequencer.SequenceEditorNode
			Default Value: 
	Method: _IsDecendantOf:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04CB9BB0
		Ram Offset 0x184cba7b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: node
			Type: ProjectM.Sequencer.SequenceEditorNode
			Default Value: 
		Parameter 1:
			Name: level
			Type: System.Int32
			Default Value: 0
	Method: GetPathString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04CB7750
		Ram Offset 0x184cb8350
		Virtual Method Slot: 65535

	Method: InternalGetPathString:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04CB8120
		Ram Offset 0x184cb8d20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: path
			Type: System.Collections.Generic.List`1<System.String>
			Default Value: 
	Method: .ctor:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04CB5920
		Ram Offset 0x184cb6520
		Virtual Method Slot: 65535
