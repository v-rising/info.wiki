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
		File Offset 0x04E3D1A0
		Ram Offset 0x184e3dda0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: capacity
			Type: System.Int32
			Default Value: 
	Method: Add:
		Accessibility: Public
		Return Type: StunMetrics.Collections.ListNodeId
		File Offset 0x04E3BBB0
		Ram Offset 0x184e3c7b0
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
		File Offset 0x04E3C6B0
		Ram Offset 0x184e3d2b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: listId
			Type: StunMetrics.Collections.ListNodeId
			Default Value: 
	Method: Remove:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04E3C8F0
		Ram Offset 0x184e3d4f0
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
		File Offset 0x04E3C2F0
		Ram Offset 0x184e3cef0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeId
			Type: StunMetrics.Collections.ListNodeId
			Default Value: 
	Method: GetOrderedNode:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04E3C410
		Ram Offset 0x184e3d010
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
		File Offset 0x04E3CBD0
		Ram Offset 0x184e3d7d0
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
		File Offset 0x04E3C690
		Ram Offset 0x184e3d290
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeId
			Type: StunMetrics.Collections.ListNodeId
			Default Value: 
	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04E3CF50
		Ram Offset 0x184e3db50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeId
			Type: StunMetrics.Collections.ListSystem`1/Node<T>
			Default Value: 
	Method: GetEnumerator:
		Accessibility: Public
		Return Type: StunMetrics.Collections.ListSystem`1/Enumerator<T>
		File Offset 0x04E3C060
		Ram Offset 0x184e3cc60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: list
			Type: StunMetrics.Collections.ListNodeId
			Default Value: 
	Method: TryGet:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04E3CA40
		Ram Offset 0x184e3d640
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
		File Offset 0x04E3BEC0
		Ram Offset 0x184e3cac0
		Virtual Method Slot: 65535
