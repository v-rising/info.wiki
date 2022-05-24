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
		File Offset 0x00C944C0
		Ram Offset 0x180c956c0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0365FBD0
		Ram Offset 0x183660dd0
		Virtual Method Slot: 65535

	Method: GetSetupGraphs:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode_Graph>
		File Offset 0x0365EF60
		Ram Offset 0x183660160
		Virtual Method Slot: 65535

	Method: GetExposedNodes:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode>
		File Offset 0x0365ED60
		Ram Offset 0x18365ff60
		Virtual Method Slot: 65535

	Method: GetNodes:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<T>
		File Offset 0x01940890
		Ram Offset 0x181941a90
		Virtual Method Slot: 65535

	Method: InternalGetNodes:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01940910
		Ram Offset 0x181941b10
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
		File Offset 0x0365F1C0
		Ram Offset 0x1836603c0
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
		File Offset 0x0365EBC0
		Ram Offset 0x18365fdc0
		Virtual Method Slot: 65535

	Method: get_RootNode:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.SequenceEditorNode_FlowNode
		File Offset 0x00C71E40
		Ram Offset 0x180c73040
		Virtual Method Slot: 65535

	Method: get_Blackboard:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.Sequencer.BlackboardParameter>
		File Offset 0x00C74570
		Ram Offset 0x180c75770
		Virtual Method Slot: 65535

	Method: get_AnimationCollectionGuid:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00C71F40
		Ram Offset 0x180c73140
		Virtual Method Slot: 65535

	Method: set_AnimationCollectionGuid:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C81A80
		Ram Offset 0x180c82c80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_GuidHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00FF7350
		Ram Offset 0x180ff8550
		Virtual Method Slot: 65535

	Method: get_Guid:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00C71E20
		Ram Offset 0x180c73020
		Virtual Method Slot: 65535

	Method: SetRootNode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0365F870
		Ram Offset 0x183660a70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: node
			Type: ProjectM.Sequencer.SequenceEditorNode_FlowNode
			Default Value: 
	Method: SortBlackboardParameters:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0365F930
		Ram Offset 0x183660b30
		Virtual Method Slot: 65535

	Method: AddBlackboardParameter:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0365D970
		Ram Offset 0x18365eb70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: parameter
			Type: ProjectM.Sequencer.BlackboardParameter
			Default Value: 
	Method: BlackboardParameterExists:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0365DB60
		Ram Offset 0x18365ed60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guid
			Type: System.String
			Default Value: 
	Method: BlackboardParameterWithNameExists:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0365DE60
		Ram Offset 0x18365f060
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
	Method: BlackboardParameterSort:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x0365DD20
		Ram Offset 0x18365ef20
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
		File Offset 0x0365E070
		Ram Offset 0x18365f270
		Virtual Method Slot: 65535

		Parameter 0:
			Name: parameter
			Type: ProjectM.Sequencer.BlackboardParameter
			Default Value: 
	Method: DelBlackboardParameter:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0365E000
		Ram Offset 0x18365f200
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: MoveNode:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0365F380
		Ram Offset 0x183660580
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
		File Offset 0x0365E1B0
		Ram Offset 0x18365f3b0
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
		File Offset 0x0365EA60
		Ram Offset 0x18365fc60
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
		File Offset 0x0365EDE0
		Ram Offset 0x18365ffe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: node
			Type: ProjectM.Sequencer.SequenceEditorNode
			Default Value: 
	Method: CanMoveNode:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00C74F60
		Ram Offset 0x180c76160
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
		File Offset 0x0365F590
		Ram Offset 0x183660790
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
		File Offset 0x01940BA0
		Ram Offset 0x181941da0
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
		File Offset 0x0365F9E0
		Ram Offset 0x183660be0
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
		File Offset 0x0365E460
		Ram Offset 0x18365f660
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
		File Offset 0x00E1C060
		Ram Offset 0x180e1d260
		Virtual Method Slot: 65535

	Method: OnBeforeSerialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00E1C060
		Ram Offset 0x180e1d260
		Virtual Method Slot: 4

	Method: OnAfterDeserialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 5

	Method: FindUniqueBlackboardParameterName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0365EA40
		Ram Offset 0x18365fc40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
	Method: FindUniqueBlackboardParameterName2:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x0365E830
		Ram Offset 0x18365fa30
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
		File Offset 0x0365F860
		Ram Offset 0x183660a60
		Virtual Method Slot: 6
