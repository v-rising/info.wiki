Type: Enumerator


	Generated Pseudocode:

	Declaring Type: StunShared.LinkedNodes`1/Enumerator
	Node get_Current()
		Node _Current = this._Current
		return _Current



	Generated Pseudocode:

	Declaring Type: StunShared.LinkedNodes`1/Enumerator
	System.Void .ctor(StunShared.LinkedNodes`1/GetNextNode<Node> getNext, Node node)
		this._GetNext = getNext
		this._Start = node
		this._Current = node
		this._Next = node
		return



	Generated Pseudocode:

	Declaring Type: StunShared.LinkedNodes`1/Enumerator
	System.Boolean MoveNext()

		Node emptyNode = StunShared.LinkedNodes`1<Node>.get_EmptyNode()

		System.Boolean boolean = .Equals()

		if (boolean == False)
		    this._Current = constant5

		    Node node = .Invoke()
		    this._Next = node
		    return True
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.LinkedNodes`1/Enumerator
	System.Void Reset()
		Node _Start = this._Start
		this._Current = _Start
		this._Next = _Start
		return



	Generated Pseudocode:

	Declaring Type: StunShared.LinkedNodes`1/Enumerator
	System.Boolean Equals(StunShared.LinkedNodes`1/Enumerator<Node> other)
		Node _Next = other._Next

		System.Boolean boolean = System.Delegate.op_Equality()

		if (boolean != False)
		    Node _Next2 = other._Next

		    System.Boolean boolean2 = .Equals()

		    if (boolean2 != False)
		        Node _Next3 = other._Next

		        System.Boolean boolean3 = .Equals()

		        if (boolean3 != False)
		            Node _Next4 = other._Next

		            System.Boolean boolean4 = .Equals()
		            return boolean4
		        endif
                
		        ulong local15 = 0
		        return local15


