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
		File Offset 0x00C76B10
		Ram Offset 0x180c77d10
		Virtual Method Slot: 4

	Method: get_IsInfinite:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00C76AE0
		Ram Offset 0x180c77ce0
		Virtual Method Slot: 65535

	Method: get_IsExposed:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00DF2540
		Ram Offset 0x180df3740
		Virtual Method Slot: 65535

	Method: get_Guid:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00C71E20
		Ram Offset 0x180c73020
		Virtual Method Slot: 65535

	Method: set_Guid:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C80FC0
		Ram Offset 0x180c821c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_Parent:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.SequenceEditorNode_FlowNode
		File Offset 0x00C71E10
		Ram Offset 0x180c73010
		Virtual Method Slot: 65535

	Method: set_Parent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C81BA0
		Ram Offset 0x180c82da0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.SequenceEditorNode_FlowNode
			Default Value: 
	Method: get_Name:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00C74620
		Ram Offset 0x180c75820
		Virtual Method Slot: 65535

	Method: set_Name:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C81B80
		Ram Offset 0x180c82d80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_ExposeIdentifier:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0365D7B0
		Ram Offset 0x18365e9b0
		Virtual Method Slot: 65535

	Method: set_ExposeIdentifier:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C75F50
		Ram Offset 0x180c77150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_RawExposeIdentifier:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00C74570
		Ram Offset 0x180c75770
		Virtual Method Slot: 65535

	Method: get_Enabled:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00C76AF0
		Ram Offset 0x180c77cf0
		Virtual Method Slot: 65535

	Method: set_Enabled:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01305CE0
		Ram Offset 0x181306ee0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_Sequence:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.SequenceEditorObject
		File Offset 0x00C74560
		Ram Offset 0x180c75760
		Virtual Method Slot: 65535

	Method: set_Sequence:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C81F90
		Ram Offset 0x180c83190
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.SequenceEditorObject
			Default Value: 
	Method: get_VisualElement:
		Accessibility: Public
		Return Type: UnityEngine.UIElements.VisualElement
		File Offset 0x00C71F20
		Ram Offset 0x180c73120
		Virtual Method Slot: 65535

	Method: set_VisualElement:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C82C60
		Ram Offset 0x180c83e60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: UnityEngine.UIElements.VisualElement
			Default Value: 
	Method: add_OnDoRedraw:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0365D670
		Ram Offset 0x18365e870
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.SequenceEditorNode/VoidDelegate
			Default Value: 
	Method: remove_OnDoRedraw:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0365D8D0
		Ram Offset 0x18365ead0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Sequencer.SequenceEditorNode/VoidDelegate
			Default Value: 
	Method: get_ExtendedName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0365D7F0
		Ram Offset 0x18365e9f0
		Virtual Method Slot: 5

	Method: get_IconClass:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0365D890
		Ram Offset 0x18365ea90
		Virtual Method Slot: 6

	Method: get_UseParallelParentDuration:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00C74F60
		Ram Offset 0x180c76160
		Virtual Method Slot: 7

	Method: IsUsingParallelParentDuration:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0365BCE0
		Ram Offset 0x18365cee0
		Virtual Method Slot: 65535

	Method: Create:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03659420
		Ram Offset 0x18365a620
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
		File Offset 0x0365BB10
		Ram Offset 0x18365cd10
		Virtual Method Slot: 65535

	Method: CreateNewGuid:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03659390
		Ram Offset 0x18365a590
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
		File Offset 0x00C76AE0
		Ram Offset 0x180c77ce0
		Virtual Method Slot: 9

	Method: GetNodeStatus:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.NodeStatus
		File Offset 0x00C796F0
		Ram Offset 0x180c7a8f0
		Virtual Method Slot: 10

	Method: GetPreviewDuration:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x0365B0C0
		Ram Offset 0x18365c2c0
		Virtual Method Slot: 65535

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 11

	Method: get_HasParent:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0365D830
		Ram Offset 0x18365ea30
		Virtual Method Slot: 65535

	Method: get_EnabledInTree:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0365D710
		Ram Offset 0x18365e910
		Virtual Method Slot: 65535

	Method: get_Level:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0365D8C0
		Ram Offset 0x18365eac0
		Virtual Method Slot: 65535

	Method: GetLevel:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x0365AF90
		Ram Offset 0x18365c190
		Virtual Method Slot: 65535

		Parameter 0:
			Name: level
			Type: System.Int32
			Default Value: 0
	Method: RemoveFromHierarchy:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0365C560
		Ram Offset 0x18365d760
		Virtual Method Slot: 65535

	Method: OnVersionChanged:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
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
		File Offset 0x0365D1D0
		Ram Offset 0x18365e3d0
		Virtual Method Slot: 13

	Method: IsSelfOrDecendantOf:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0365BBE0
		Ram Offset 0x18365cde0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: node
			Type: ProjectM.Sequencer.SequenceEditorNode
			Default Value: 
	Method: IsDecendantOf:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0365BB30
		Ram Offset 0x18365cd30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: node
			Type: ProjectM.Sequencer.SequenceEditorNode
			Default Value: 
	Method: _IsDecendantOf:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0365D570
		Ram Offset 0x18365e770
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
		File Offset 0x0365B030
		Ram Offset 0x18365c230
		Virtual Method Slot: 65535

	Method: InternalGetPathString:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0365BA00
		Ram Offset 0x18365cc00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: path
			Type: System.Collections.Generic.List`1<System.String>
			Default Value: 
	Method: .ctor:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x036591E0
		Ram Offset 0x18365a3e0
		Virtual Method Slot: 65535
