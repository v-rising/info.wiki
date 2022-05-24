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
		File Offset 0x00616DD0
		Ram Offset 0x1806179d0
		Virtual Method Slot: 65535

	Method: get_PlaybackType:
		Accessibility: Public
		Return Type: Stunlock.Sequencer.GraphPlaybackType
		File Offset 0x004BFA40
		Ram Offset 0x1804c0640
		Virtual Method Slot: 65535

	Method: get_NodeCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x04CC0E00
		Ram Offset 0x184cc1a00
		Virtual Method Slot: 65535

	Method: Create:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CBE6E0
		Ram Offset 0x184cbf2e0
		Virtual Method Slot: 65535

	Method: AddNode:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.SequenceGraphNode
		File Offset 0x04CBC500
		Ram Offset 0x184cbd100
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
		File Offset 0x04CBC600
		Ram Offset 0x184cbd200
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeType
			Type: ProjectM.Sequencer.GraphFunction
			Default Value: 
	Method: TryGetNodeByGuid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04CC0130
		Ram Offset 0x184cc0d30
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
		File Offset 0x04CC0640
		Ram Offset 0x184cc1240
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
		File Offset 0x04CBF4D0
		Ram Offset 0x184cc00d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: node
			Type: ProjectM.Sequencer.SequenceGraphNode
			Default Value: 
	Method: NodeHasAnyConnectionToAnyOfTheseSockets:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04CBF290
		Ram Offset 0x184cbfe90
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
		File Offset 0x04CBFCA0
		Ram Offset 0x184cc08a0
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
		File Offset 0x04CBE780
		Ram Offset 0x184cbf380
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sockets
			Type: System.Collections.Generic.List`1<System.String>
			Default Value: 
	Method: CanConnect:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04CBC590
		Ram Offset 0x184cbd190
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
		File Offset 0x04CBF150
		Ram Offset 0x184cbfd50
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
		File Offset 0x04CBFE20
		Ram Offset 0x184cc0a20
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
		File Offset 0x04CBEBD0
		Ram Offset 0x184cbf7d0
		Virtual Method Slot: 65535

	Method: GetOutValueInSockets:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeInSocket>
		File Offset 0x04CBEE90
		Ram Offset 0x184cbfa90
		Virtual Method Slot: 65535

	Method: GetNodes:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<T>
		File Offset 0x0055ECA0
		Ram Offset 0x18055f8a0
		Virtual Method Slot: 65535

	Method: TryGetOutSocket:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04CC0330
		Ram Offset 0x184cc0f30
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
		File Offset 0x04CC0880
		Ram Offset 0x184cc1480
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
		File Offset 0x04CBE710
		Ram Offset 0x184cbf310
		Virtual Method Slot: 65535

		Parameter 0:
			Name: node
			Type: ProjectM.Sequencer.SequenceGraphNode
			Default Value: 
	Method: DuplicateNode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CBEB60
		Ram Offset 0x184cbf760
		Virtual Method Slot: 65535

		Parameter 0:
			Name: node
			Type: ProjectM.Sequencer.SequenceGraphNode
			Default Value: 
	Method: RemoveConnections:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CBF7B0
		Ram Offset 0x184cc03b0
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
		File Offset 0x04CC0D80
		Ram Offset 0x184cc1980
		Virtual Method Slot: 65535

	Method: ProjectM.Sequencer.ISequenceEditorObject.get_name:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x04CBBEA0
		Ram Offset 0x184cbcaa0
		Virtual Method Slot: 4

	Method: <SetSocketType>b__15_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04CC0D70
		Ram Offset 0x184cc1970
		Virtual Method Slot: 65535

		Parameter 0:
			Name: changedSockets
			Type: System.Collections.Generic.List`1<System.String>
			Default Value: 