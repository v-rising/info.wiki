Type: StunMetrics.Collections.ListSystem`1:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		StunMetrics.Collections.ListSystem`1/Node
		StunMetrics.Collections.ListSystem`1/Enumerator

	Field: _Nodes
		Type: StunMetrics.Collections.ListSystem`1/Node<T>[]
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _IdCollection
		Type: StunMetrics.Collections.SafeIdCollection_RWLock
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _GetNextNode
		Type: StunShared.LinkedNodes`1/GetNextNode<StunMetrics.Collections.ListNodeId>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _GetOrderedNode
		Type: StunShared.LinkedNodes`1/GetOrderedNode<StunMetrics.Collections.ListNodeId>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _UpdateNode
		Type: StunShared.LinkedNodes`1/UpdateDoubleNode<StunMetrics.Collections.ListNodeId>
		Offset in Defining Type: 0x0
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x051ED000
		Ram Offset 0x1851ee200
		Virtual Method Slot: 65535

		Parameter 0:
			Name: capacity
			Type: System.Int32
			Default Value: 
	Method: Add:
		Accessibility: Public
		Return Type: StunMetrics.Collections.ListNodeId
		File Offset 0x051EBA10
		Ram Offset 0x1851ecc10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: toList
			Type: StunMetrics.Collections.ListNodeId
			Default Value: 
		Parameter 1:
			Name: value
			Type: T
			Default Value: 
		Parameter 2:
			Name: order
			Type: System.Int32
			Default Value: 
	Method: RemoveList:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x051EC510
		Ram Offset 0x1851ed710
		Virtual Method Slot: 65535

		Parameter 0:
			Name: listId
			Type: StunMetrics.Collections.ListNodeId
			Default Value: 
	Method: Remove:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x051EC750
		Ram Offset 0x1851ed950
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fromList
			Type: StunMetrics.Collections.ListNodeId
			Default Value: 
		Parameter 1:
			Name: nodeId
			Type: StunMetrics.Collections.ListNodeId
			Default Value: 
	Method: GetNextNode:
		Accessibility: Private
		Return Type: StunMetrics.Collections.ListNodeId
		File Offset 0x051EC150
		Ram Offset 0x1851ed350
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeId
			Type: StunMetrics.Collections.ListNodeId
			Default Value: 
	Method: GetOrderedNode:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x051EC270
		Ram Offset 0x1851ed470
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeId
			Type: StunMetrics.Collections.ListNodeId
			Default Value: 
		Parameter 1:
			Name: next
			Type: StunMetrics.Collections.ListNodeId
			Default Value: 
		Parameter 2:
			Name: order
			Type: System.Int32
			Default Value: 
	Method: UpdateNode:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x051ECA30
		Ram Offset 0x1851edc30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeId
			Type: StunMetrics.Collections.ListNodeId
			Default Value: 
		Parameter 1:
			Name: previous
			Type: System.Nullable`1<StunMetrics.Collections.ListNodeId>
			Default Value: 
		Parameter 2:
			Name: next
			Type: System.Nullable`1<StunMetrics.Collections.ListNodeId>
			Default Value: 
	Method: IsActive:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x051EC4F0
		Ram Offset 0x1851ed6f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeId
			Type: StunMetrics.Collections.ListNodeId
			Default Value: 
	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x051ECDB0
		Ram Offset 0x1851edfb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeId
			Type: StunMetrics.Collections.ListSystem`1/Node<T>
			Default Value: 
	Method: GetEnumerator:
		Accessibility: Public
		Return Type: StunMetrics.Collections.ListSystem`1/Enumerator<T>
		File Offset 0x051EBEC0
		Ram Offset 0x1851ed0c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: list
			Type: StunMetrics.Collections.ListNodeId
			Default Value: 
	Method: TryGet:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x051EC8A0
		Ram Offset 0x1851edaa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeId
			Type: StunMetrics.Collections.ListNodeId
			Default Value: 
		Parameter 1:
			Name: node
			Type: StunMetrics.Collections.ListSystem`1/Node<T>
			Default Value: 
	Method: Clear:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x051EBD20
		Ram Offset 0x1851ecf20
		Virtual Method Slot: 65535
