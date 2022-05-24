Type: ProjectM.Sequencer.SequenceEditorObject:
	Base Class: 
		UnityEngine.ScriptableObject

	Interfaces:
		UnityEngine.ISerializationCallbackReceiver
		ProjectM.Sequencer.ISequenceEditorObject

	Field: _RootNode
		Type: ProjectM.Sequencer.SequenceEditorNode_FlowNode
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _Blackboard
		Type: System.Collections.Generic.List`1<ProjectM.Sequencer.BlackboardParameter>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _AnimationCollectionGuid
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _Guid
		Type: System.String
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _HashVersion
		Type: System.Int32
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _CachedNodes
		Type: System.Collections.Generic.Dictionary`2<System.String,ProjectM.Sequencer.SequenceEditorNode>
		Offset in Defining Type: 0x40
		Has Default: False

	Method: get_HashVersion:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00109520
		Ram Offset 0x18010a120
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CBC210
		Ram Offset 0x184cbce10
		Virtual Method Slot: 65535

	Method: GetSetupGraphs:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode_Graph>
		File Offset 0x04CBB5A0
		Ram Offset 0x184cbc1a0
		Virtual Method Slot: 65535

	Method: GetExposedNodes:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode>
		File Offset 0x04CBB3A0
		Ram Offset 0x184cbbfa0
		Virtual Method Slot: 65535

	Method: GetNodes:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<T>
		File Offset 0x0055E7C0
		Ram Offset 0x18055f3c0
		Virtual Method Slot: 65535

	Method: InternalGetNodes:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0055E840
		Ram Offset 0x18055f440
		Virtual Method Slot: 65535

		Parameter 0:
			Name: node
			Type: ProjectM.Sequencer.SequenceEditorNode
			Default Value: 
		Parameter 1:
			Name: nodes
			Type: System.Collections.Generic.List`1<T>
			Default Value: 
	Method: InternalGetExposedNodes:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04CBB800
		Ram Offset 0x184cbc400
		Virtual Method Slot: 65535

		Parameter 0:
			Name: node
			Type: ProjectM.Sequencer.SequenceEditorNode
			Default Value: 
		Parameter 1:
			Name: exposedNodes
			Type: System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode>
			Default Value: 
	Method: GetExposedBlackboardParameters:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.Sequencer.BlackboardParameter>
		File Offset 0x04CBB200
		Ram Offset 0x184cbbe00
		Virtual Method Slot: 65535

	Method: get_RootNode:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.SequenceEditorNode_FlowNode
		File Offset 0x00616DD0
		Ram Offset 0x1806179d0
		Virtual Method Slot: 65535

	Method: get_Blackboard:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.Sequencer.BlackboardParameter>
		File Offset 0x00792F40
		Ram Offset 0x180793b40
		Virtual Method Slot: 65535

	Method: get_AnimationCollectionGuid:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00879260
		Ram Offset 0x180879e60
		Virtual Method Slot: 65535

	Method: set_AnimationCollectionGuid:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00879270
		Ram Offset 0x180879e70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_GuidHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0243E3D0
		Ram Offset 0x18243efd0
		Virtual Method Slot: 65535

	Method: get_Guid:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x004BFA30
		Ram Offset 0x1804c0630
		Virtual Method Slot: 65535

	Method: SetRootNode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CBBEB0
		Ram Offset 0x184cbcab0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: node
			Type: ProjectM.Sequencer.SequenceEditorNode_FlowNode
			Default Value: 
	Method: SortBlackboardParameters:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CBBF70
		Ram Offset 0x184cbcb70
		Virtual Method Slot: 65535

	Method: AddBlackboardParameter:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CB9FB0
		Ram Offset 0x184cbabb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: parameter
			Type: ProjectM.Sequencer.BlackboardParameter
			Default Value: 
	Method: BlackboardParameterExists:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04CBA1A0
		Ram Offset 0x184cbada0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guid
			Type: System.String
			Default Value: 
	Method: BlackboardParameterWithNameExists:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04CBA4A0
		Ram Offset 0x184cbb0a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
	Method: BlackboardParameterSort:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x04CBA360
		Ram Offset 0x184cbaf60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: x
			Type: ProjectM.Sequencer.BlackboardParameter
			Default Value: 
		Parameter 1:
			Name: y
			Type: ProjectM.Sequencer.BlackboardParameter
			Default Value: 
	Method: DelBlackboardParameter:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CBA6B0
		Ram Offset 0x184cbb2b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: parameter
			Type: ProjectM.Sequencer.BlackboardParameter
			Default Value: 
	Method: DelBlackboardParameter:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CBA640
		Ram Offset 0x184cbb240
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: MoveNode:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04CBB9C0
		Ram Offset 0x184cbc5c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: node
			Type: ProjectM.Sequencer.SequenceEditorNode
			Default Value: 
		Parameter 1:
			Name: direction
			Type: System.Int32
			Default Value: 
	Method: FindNextNode:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.SequenceEditorNode
		File Offset 0x04CBA7F0
		Ram Offset 0x184cbb3f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: currentNode
			Type: ProjectM.Sequencer.SequenceEditorNode
			Default Value: 
		Parameter 1:
			Name: direction
			Type: System.Int32
			Default Value: 
	Method: GetDeepestChild:
		Accessibility: Private
		Return Type: ProjectM.Sequencer.SequenceEditorNode
		File Offset 0x04CBB0A0
		Ram Offset 0x184cbbca0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: node
			Type: ProjectM.Sequencer.SequenceEditorNode
			Default Value: 
		Parameter 1:
			Name: onlyOpen
			Type: System.Boolean
			Default Value: 
	Method: GetParentNextSibling:
		Accessibility: Private
		Return Type: ProjectM.Sequencer.SequenceEditorNode
		File Offset 0x04CBB420
		Ram Offset 0x184cbc020
		Virtual Method Slot: 65535

		Parameter 0:
			Name: node
			Type: ProjectM.Sequencer.SequenceEditorNode
			Default Value: 
	Method: CanMoveNode:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x004B2990
		Ram Offset 0x1804b3590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeToMove
			Type: ProjectM.Sequencer.SequenceEditorNode
			Default Value: 
		Parameter 1:
			Name: destinationNode
			Type: ProjectM.Sequencer.SequenceEditorNode
			Default Value: 
	Method: PlaceNode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CBBBD0
		Ram Offset 0x184cbc7d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeToPlace
			Type: ProjectM.Sequencer.SequenceEditorNode
			Default Value: 
		Parameter 1:
			Name: destinationNode
			Type: ProjectM.Sequencer.SequenceEditorNode
			Default Value: 
	Method: TryGetNodeByGuid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0055EAD0
		Ram Offset 0x18055f6d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guid
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: node
			Type: T
			Default Value: 
	Method: TryGetBlackboardParameter:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04CBC020
		Ram Offset 0x184cbcc20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guid
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: outParameter
			Type: ProjectM.Sequencer.BlackboardParameter
			Default Value: 
	Method: FindNodeByGuid:
		Accessibility: Private
		Return Type: ProjectM.Sequencer.SequenceEditorNode
		File Offset 0x04CBAAA0
		Ram Offset 0x184cbb6a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: node
			Type: ProjectM.Sequencer.SequenceEditorNode
			Default Value: 
		Parameter 1:
			Name: guid
			Type: System.String
			Default Value: 
	Method: ValidateVersion:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023C5F90
		Ram Offset 0x1823c6b90
		Virtual Method Slot: 65535

	Method: OnBeforeSerialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023C5F90
		Ram Offset 0x1823c6b90
		Virtual Method Slot: 4

	Method: OnAfterDeserialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 5

	Method: FindUniqueBlackboardParameterName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04CBB080
		Ram Offset 0x184cbbc80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
	Method: FindUniqueBlackboardParameterName2:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x04CBAE70
		Ram Offset 0x184cbba70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: originalName
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: tryName
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: level
			Type: System.Int32
			Default Value: 
	Method: ProjectM.Sequencer.ISequenceEditorObject.get_name:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x04CBBEA0
		Ram Offset 0x184cbcaa0
		Virtual Method Slot: 6
