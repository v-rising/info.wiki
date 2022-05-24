Type: LinkedNodes`1


	Generated Pseudocode:

	Declaring Type: StunShared.LinkedNodes`1
	static Node get_EmptyNode()
		ulong local0 = 0
		return local0



	Generated Pseudocode:

	Declaring Type: StunShared.LinkedNodes`1
	static System.Void AddSorted(Node& start, Node toAdd, System.Int32 order, StunShared.LinkedNodes`1/GetOrderedNode<Node> get, StunShared.LinkedNodes`1/UpdateDoubleNode<Node> update)

		if ( == 1)
		endif
        

		if ( != 1)
            goto INSN_181D81A2B
        endif

		INSN_181D81A2B:

		if ( != 1)
            goto INSN_181D81A90
        endif

		INSN_181D81A90:
		  = .

		[instruction error - managed method being called is null]

		if ( != 1)
            goto INSN_181D81ACA
        endif

		INSN_181D81ACA:
		  = .

		[instruction error - managed method being called is null]

		if ( != 1)
            goto INSN_181D81B2B
        endif

		INSN_181D81B2B:

		if ( != 1)
            goto INSN_181D81B85
        endif

		INSN_181D81B85:
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local8 = 0

		System.Boolean boolean = .Equals()

		if (boolean != False)
            goto INSN_181D81C81
        endif
		ulong local10 = 0
		ulong local11 = 0

		if ( != 1)
            goto INSN_181D81BEF
        endif

		INSN_181D81BEF:
		  = local8.

		[instruction error - managed method being called is null]

		if ( != 1)
            goto INSN_181D81C41
        endif

		INSN_181D81C41:

		if ( != 1)
            goto INSN_181D81C53
        endif

		INSN_181D81C53:
		  = local11.
		  = local10.
		  = local11.
		  = local10.

		INSN_181D81C81:
		start. = toAdd

		if ( != 1)
            goto INSN_181D81CA6
        endif

		INSN_181D81CA6:

		if ( != 1)
            goto INSN_181D81CB7
        endif

		INSN_181D81CB7:
		  = local11.
		  = local11.
		  = local10.
		  = local11.
		ulong local12 = 0

		System.Boolean boolean2 = local11.Equals(local10) //(ListNodeId id)

		if (boolean2 != False)
            goto INSN_181D81D9D
        endif

		if ( != 1)
            goto INSN_181D81D09
        endif

		INSN_181D81D09:
		  = local11.
		  = local12.

		[instruction error - managed method being called is null]
		ulong local15 = 0

		if ( != 1)
            goto INSN_181D81D60
        endif

		INSN_181D81D60:

		if ( != 1)
            goto INSN_181D81D71
        endif

		INSN_181D81D71:
		  = local11.
		  = local15.
		  = local11.
		  = local15.

		INSN_181D81D9D:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.LinkedNodes`1
	static StunShared.LinkedNodes`1/FindResult<Node> FindOrderedLocation(Node start, Node toAdd, System.Int32 order, StunShared.LinkedNodes`1/GetOrderedNode<Node> get)
		ulong local4 = 0

		if ( == 1)
		endif
        

		if ( != 1)
            goto INSN_181D81E1F
        endif

		INSN_181D81E1F:
		  = local4.
		  = .

		System.Boolean boolean = .Equals(local4) //(ListNodeId id)

		if (boolean != False)
            goto INSN_181D81FA7
        endif

		if ( != 1)
            goto INSN_181D81E80
        endif

		INSN_181D81E80:

		if ( != 1)
            goto INSN_181D81E91
        endif

		INSN_181D81E91:
		  = boolean.

		if ( == 1)
		endif
        

		if ( != 1)
            goto INSN_181D81EF7
        endif

		INSN_181D81EF7:
		  = boolean.
		  = boolean.

		if ( != 1)
            goto INSN_181D81F57
        endif

		INSN_181D81F57:

		if ( != 1)
            goto INSN_181D81F68
        endif

		INSN_181D81F68:
		  = boolean.

		System.Boolean boolean2 = .Equals()

		if (boolean2 != False)
		endwhile
        
		goto INSN_181D8205F
        

		INSN_181D81FA7:
		  = boolean2.
		  = boolean2.
		start. = boolean2
		return start

		INSN_181D8205F:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.LinkedNodes`1
	static System.Void Remove(Node& start, Node toRemove, Node previous, Node next, StunShared.LinkedNodes`1/UpdateDoubleNode<Node> update)

		if ( == 1)
		endif
        

		if ( != 1)
            goto INSN_181D820BE
        endif

		INSN_181D820BE:
		  = .

		System.Boolean boolean = start.Equals()

		if (boolean == False)
            goto INSN_181D8219C
        endif

		if ( != 1)
            goto INSN_181D82109
        endif

		INSN_181D82109:

		if ( != 1)
            goto INSN_181D8211A
        endif

		INSN_181D8211A:
		  = boolean.
		  = .

		System.Boolean boolean2 = start.Equals()

		if (boolean2 == False)
            goto INSN_181D8219C
        endif

		if ( != 1)
            goto INSN_181D82161
        endif

		INSN_181D82161:

		if ( != 1)
            goto INSN_181D82172
        endif

		INSN_181D82172:
		  = boolean2.
		  = .
		start. = boolean2
		return

		INSN_181D8219C:

		if ( != 1)
            goto INSN_181D821B8
        endif

		INSN_181D821B8:

		if ( != 1)
            goto INSN_181D821C9
        endif

		INSN_181D821C9:
		  = boolean2.
		  = .
		boolean = boolean2

		System.Boolean boolean3 = start.Equals()

		if (boolean3 != False)
            goto INSN_181D82501
        endif

		if ( != 1)
            goto INSN_181D82224
        endif

		INSN_181D82224:

		if ( != 1)
            goto INSN_181D82235
        endif

		INSN_181D82235:
		  = boolean3.
		  = .
		ulong local11 = 0
		boolean = boolean3

		System.Boolean boolean4 = start.Equals()
		ulong local13 = 0

		if (boolean4 != False)
            goto INSN_181D82402
        endif
		ulong local14 = 0

		if ( != 1)
            goto INSN_181D82292
        endif

		INSN_181D82292:
		  = local11.

		[instruction error - managed method being called is null]

		if ( != 1)
            goto INSN_181D822F1
        endif

		INSN_181D822F1:

		if ( != 1)
            goto INSN_181D82302
        endif

		INSN_181D82302:
		  = local14.
		  = local14.
		ulong local15 = 0

		if ( != 1)
            goto INSN_181D82355
        endif

		INSN_181D82355:
		  = local11.

		[instruction error - managed method being called is null]

		if ( != 1)
            goto INSN_181D823A7
        endif

		INSN_181D823A7:

		if ( != 1)
            goto INSN_181D823B8
        endif

		INSN_181D823B8:
		  = local15.
		  = local15.
		return

		INSN_181D82402:
		  = local15.
		ulong local16 = 0
		  = local11.

		[instruction error - managed method being called is null]
		  = local16.
		  = local16.

		INSN_181D82501:
		  = local16.
		  = local11.

		[instruction error - managed method being called is null]
		ulong local18 = 0
		  = local18.
		  = local18.
		local13.m_value = local18
		throw new System.NullReferenceException()


