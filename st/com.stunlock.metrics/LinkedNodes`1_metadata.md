Type: StunShared.LinkedNodes`1:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		StunShared.LinkedNodes`1/FindResult
		StunShared.LinkedNodes`1/GetNextNode
		StunShared.LinkedNodes`1/GetOrderedNode
		StunShared.LinkedNodes`1/UpdateDoubleNode
		StunShared.LinkedNodes`1/Enumerator

	Method: get_EmptyNode:
		Accessibility: Public
		Return Type: Node
		File Offset 0x0061B9F0
		Ram Offset 0x18061c5f0
		Virtual Method Slot: 65535

	Method: AddSorted:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04E37F50
		Ram Offset 0x184e38b50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: start
			Type: Node
			Default Value: 
		Parameter 1:
			Name: toAdd
			Type: Node
			Default Value: 
		Parameter 2:
			Name: order
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: get
			Type: StunShared.LinkedNodes`1/GetOrderedNode<Node>
			Default Value: 
		Parameter 4:
			Name: update
			Type: StunShared.LinkedNodes`1/UpdateDoubleNode<Node>
			Default Value: 
	Method: FindOrderedLocation:
		Accessibility: Private
		Return Type: StunShared.LinkedNodes`1/FindResult<Node>
		File Offset 0x04E38340
		Ram Offset 0x184e38f40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: start
			Type: Node
			Default Value: 
		Parameter 1:
			Name: toAdd
			Type: Node
			Default Value: 
		Parameter 2:
			Name: order
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: get
			Type: StunShared.LinkedNodes`1/GetOrderedNode<Node>
			Default Value: 
	Method: Remove:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04E385F0
		Ram Offset 0x184e391f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: start
			Type: Node
			Default Value: 
		Parameter 1:
			Name: toRemove
			Type: Node
			Default Value: 
		Parameter 2:
			Name: previous
			Type: Node
			Default Value: 
		Parameter 3:
			Name: next
			Type: Node
			Default Value: 
		Parameter 4:
			Name: update
			Type: StunShared.LinkedNodes`1/UpdateDoubleNode<Node>
			Default Value: 