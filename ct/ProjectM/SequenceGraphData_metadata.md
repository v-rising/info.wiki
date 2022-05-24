Type: ProjectM.Sequencer.SequenceGraphData:
	Base Class: 
		UnityEngine.ScriptableObject

	Interfaces:
		ProjectM.Sequencer.ISequenceEditorObject

	Nested Types:
		ProjectM.Sequencer.SequenceGraphData/<>c__DisplayClass14_0

	Field: _GraphNodes
		Type: System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceGraphNode>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _PlaybackType
		Type: Stunlock.Sequencer.GraphPlaybackType
		Offset in Defining Type: 0x20
		Has Default: False

	Method: get_GraphNodes:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceGraphNode>
		File Offset 0x00C71E40
		Ram Offset 0x180c73040
		Virtual Method Slot: 65535

	Method: get_PlaybackType:
		Accessibility: Public
		Return Type: Stunlock.Sequencer.GraphPlaybackType
		File Offset 0x00D29A80
		Ram Offset 0x180d2ac80
		Virtual Method Slot: 65535

	Method: get_NodeCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x036647C0
		Ram Offset 0x1836659c0
		Virtual Method Slot: 65535

	Method: Create:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036620A0
		Ram Offset 0x1836632a0
		Virtual Method Slot: 65535

	Method: AddNode:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.SequenceGraphNode
		File Offset 0x0365FEC0
		Ram Offset 0x1836610c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeType
			Type: ProjectM.Sequencer.GraphFunction
			Default Value: 
		Parameter 1:
			Name: position
			Type: UnityEngine.Vector2
			Default Value: 
	Method: CreateFromNodeType:
		Accessibility: Private
		Return Type: ProjectM.Sequencer.SequenceGraphNode
		File Offset 0x0365FFC0
		Ram Offset 0x1836611c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeType
			Type: ProjectM.Sequencer.GraphFunction
			Default Value: 
	Method: TryGetNodeByGuid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03663AF0
		Ram Offset 0x183664cf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guid
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: node
			Type: ProjectM.Sequencer.SequenceGraphNode
			Default Value: 
	Method: TryGetSocketFromConnectionData:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03664000
		Ram Offset 0x183665200
		Virtual Method Slot: 65535

		Parameter 0:
			Name: connection
			Type: ProjectM.Sequencer.GraphSocketConnection
			Default Value: 
		Parameter 1:
			Name: socket
			Type: ProjectM.Sequencer.IGraphNodeSocket
			Default Value: 
	Method: NodeHasAnyConnections:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03662E90
		Ram Offset 0x183664090
		Virtual Method Slot: 65535

		Parameter 0:
			Name: node
			Type: ProjectM.Sequencer.SequenceGraphNode
			Default Value: 
	Method: NodeHasAnyConnectionToAnyOfTheseSockets:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x03662C50
		Ram Offset 0x183663e50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: node
			Type: ProjectM.Sequencer.SequenceGraphNode
			Default Value: 
		Parameter 1:
			Name: outSockets
			Type: System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeOutSocket>
			Default Value: 
	Method: SetSocketType:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03663660
		Ram Offset 0x183664860
		Virtual Method Slot: 65535

		Parameter 0:
			Name: node
			Type: ProjectM.Sequencer.SequenceGraphNode
			Default Value: 
		Parameter 1:
			Name: socket
			Type: ProjectM.Sequencer.IGraphNodeSocket
			Default Value: 
		Parameter 2:
			Name: newSocketType
			Type: Stunlock.Sequencer.BlackboardRegisterType
			Default Value: 
		Parameter 3:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: DisconnectTheseOutSockets:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03662140
		Ram Offset 0x183663340
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sockets
			Type: System.Collections.Generic.List`1<System.String>
			Default Value: 
	Method: CanConnect:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0365FF50
		Ram Offset 0x183661150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: toSocket
			Type: ProjectM.Sequencer.IGraphNodeSocket
			Default Value: 
		Parameter 1:
			Name: fromSocket
			Type: ProjectM.Sequencer.IGraphNodeSocket
			Default Value: 
	Method: MakeConnection:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03662B10
		Ram Offset 0x183663d10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: toSocket
			Type: ProjectM.Sequencer.IGraphNodeSocket
			Default Value: 
		Parameter 1:
			Name: fromSocket
			Type: ProjectM.Sequencer.IGraphNodeSocket
			Default Value: 
	Method: TryGetInSocket:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x036637E0
		Ram Offset 0x1836649e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: socketGuid
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: socket
			Type: ProjectM.Sequencer.GraphNodeInSocket
			Default Value: 
	Method: GetInValueOutSockets:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeOutSocket>
		File Offset 0x03662590
		Ram Offset 0x183663790
		Virtual Method Slot: 65535

	Method: GetOutValueInSockets:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeInSocket>
		File Offset 0x03662850
		Ram Offset 0x183663a50
		Virtual Method Slot: 65535

	Method: GetNodes:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<T>
		File Offset 0x01940D70
		Ram Offset 0x181941f70
		Virtual Method Slot: 65535

	Method: TryGetOutSocket:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03663CF0
		Ram Offset 0x183664ef0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: socketGuid
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: socket
			Type: ProjectM.Sequencer.GraphNodeOutSocket
			Default Value: 
	Method: TryGetSocketParent:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03664240
		Ram Offset 0x183665440
		Virtual Method Slot: 65535

		Parameter 0:
			Name: socketGuid
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: node
			Type: ProjectM.Sequencer.SequenceGraphNode
			Default Value: 
	Method: DeleteNode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036620D0
		Ram Offset 0x1836632d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: node
			Type: ProjectM.Sequencer.SequenceGraphNode
			Default Value: 
	Method: DuplicateNode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03662520
		Ram Offset 0x183663720
		Virtual Method Slot: 65535

		Parameter 0:
			Name: node
			Type: ProjectM.Sequencer.SequenceGraphNode
			Default Value: 
	Method: RemoveConnections:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03663170
		Ram Offset 0x183664370
		Virtual Method Slot: 65535

		Parameter 0:
			Name: node
			Type: ProjectM.Sequencer.SequenceGraphNode
			Default Value: 
		Parameter 1:
			Name: disconnectType
			Type: ProjectM.Sequencer.DisconnectType
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03664740
		Ram Offset 0x183665940
		Virtual Method Slot: 65535

	Method: ProjectM.Sequencer.ISequenceEditorObject.get_name:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x0365F860
		Ram Offset 0x183660a60
		Virtual Method Slot: 4

	Method: <SetSocketType>b__15_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03664730
		Ram Offset 0x183665930
		Virtual Method Slot: 65535

		Parameter 0:
			Name: changedSockets
			Type: System.Collections.Generic.List`1<System.String>
			Default Value: 