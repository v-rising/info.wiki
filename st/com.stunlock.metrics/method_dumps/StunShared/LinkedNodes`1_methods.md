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
            goto INSN_184E38BAB
        endif

		INSN_184E38BAB:

		if ( != 1)
            goto INSN_184E38C10
        endif

		INSN_184E38C10:
		  = .

		[instruction error - managed method being called is null]

		if ( != 1)
            goto INSN_184E38C4A
        endif

		INSN_184E38C4A:
		  = .

		[instruction error - managed method being called is null]

		if ( != 1)
            goto INSN_184E38CAB
        endif

		INSN_184E38CAB:

		if ( != 1)
            goto INSN_184E38D05
        endif

		INSN_184E38D05:
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local8 = 0

		System.Boolean boolean = .Equals()

		if (boolean != False)
            goto INSN_184E38E01
        endif
		ulong local10 = 0
		ulong local11 = 0

		if ( != 1)
            goto INSN_184E38D6F
        endif

		INSN_184E38D6F:
		  = local8.

		[instruction error - managed method being called is null]

		if ( != 1)
            goto INSN_184E38DC1
        endif

		INSN_184E38DC1:

		if ( != 1)
            goto INSN_184E38DD3
        endif

		INSN_184E38DD3:
		  = local11.
		  = local10.
		  = local11.
		  = local10.

		INSN_184E38E01:
		start. = toAdd

		if ( != 1)
            goto INSN_184E38E26
        endif

		INSN_184E38E26:

		if ( != 1)
            goto INSN_184E38E37
        endif

		INSN_184E38E37:
		  = local11.
		  = local11.
		  = local10.
		  = local11.
		ulong local12 = 0

		System.Boolean boolean2 = local11.Equals(local10) //(ListNodeId id)

		if (boolean2 != False)
            goto INSN_184E38F1D
        endif

		if ( != 1)
            goto INSN_184E38E89
        endif

		INSN_184E38E89:
		  = local11.
		  = local12.

		[instruction error - managed method being called is null]
		ulong local15 = 0

		if ( != 1)
            goto INSN_184E38EE0
        endif

		INSN_184E38EE0:

		if ( != 1)
            goto INSN_184E38EF1
        endif

		INSN_184E38EF1:
		  = local11.
		  = local15.
		  = local11.
		  = local15.

		INSN_184E38F1D:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.LinkedNodes`1
	static StunShared.LinkedNodes`1/FindResult<Node> FindOrderedLocation(Node start, Node toAdd, System.Int32 order, StunShared.LinkedNodes`1/GetOrderedNode<Node> get)
		ulong local4 = 0

		if ( == 1)
		endif
        

		if ( != 1)
            goto INSN_184E38F9F
        endif

		INSN_184E38F9F:
		  = local4.
		  = .

		System.Boolean boolean = .Equals(local4) //(ListNodeId id)

		if (boolean != False)
            goto INSN_184E39127
        endif

		if ( != 1)
            goto INSN_184E39000
        endif

		INSN_184E39000:

		if ( != 1)
            goto INSN_184E39011
        endif

		INSN_184E39011:
		  = boolean.

		if ( == 1)
		endif
        

		if ( != 1)
            goto INSN_184E39077
        endif

		INSN_184E39077:
		  = boolean.
		  = boolean.

		if ( != 1)
            goto INSN_184E390D7
        endif

		INSN_184E390D7:

		if ( != 1)
            goto INSN_184E390E8
        endif

		INSN_184E390E8:
		  = boolean.

		System.Boolean boolean2 = .Equals()

		if (boolean2 != False)
		endwhile
        
		goto INSN_184E391DF
        

		INSN_184E39127:
		  = boolean2.
		  = boolean2.
		start. = boolean2
		return start

		INSN_184E391DF:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.LinkedNodes`1
	static System.Void Remove(Node& start, Node toRemove, Node previous, Node next, StunShared.LinkedNodes`1/UpdateDoubleNode<Node> update)

		if ( == 1)
		endif
        

		if ( != 1)
            goto INSN_184E3923E
        endif

		INSN_184E3923E:
		  = .

		System.Boolean boolean = start.Equals()

		if (boolean == False)
            goto INSN_184E3931C
        endif

		if ( != 1)
            goto INSN_184E39289
        endif

		INSN_184E39289:

		if ( != 1)
            goto INSN_184E3929A
        endif

		INSN_184E3929A:
		  = boolean.
		  = .

		System.Boolean boolean2 = start.Equals()

		if (boolean2 == False)
            goto INSN_184E3931C
        endif

		if ( != 1)
            goto INSN_184E392E1
        endif

		INSN_184E392E1:

		if ( != 1)
            goto INSN_184E392F2
        endif

		INSN_184E392F2:
		  = boolean2.
		  = .
		start. = boolean2
		return

		INSN_184E3931C:

		if ( != 1)
            goto INSN_184E39338
        endif

		INSN_184E39338:

		if ( != 1)
            goto INSN_184E39349
        endif

		INSN_184E39349:
		  = boolean2.
		  = .
		boolean = boolean2

		System.Boolean boolean3 = start.Equals()

		if (boolean3 != False)
            goto INSN_184E39681
        endif

		if ( != 1)
            goto INSN_184E393A4
        endif

		INSN_184E393A4:

		if ( != 1)
            goto INSN_184E393B5
        endif

		INSN_184E393B5:
		  = boolean3.
		  = .
		ulong local11 = 0
		boolean = boolean3

		System.Boolean boolean4 = start.Equals()
		ulong local13 = 0

		if (boolean4 != False)
            goto INSN_184E39582
        endif
		ulong local14 = 0

		if ( != 1)
            goto INSN_184E39412
        endif

		INSN_184E39412:
		  = local11.

		[instruction error - managed method being called is null]

		if ( != 1)
            goto INSN_184E39471
        endif

		INSN_184E39471:

		if ( != 1)
            goto INSN_184E39482
        endif

		INSN_184E39482:
		  = local14.
		  = local14.
		ulong local15 = 0

		if ( != 1)
            goto INSN_184E394D5
        endif

		INSN_184E394D5:
		  = local11.

		[instruction error - managed method being called is null]

		if ( != 1)
            goto INSN_184E39527
        endif

		INSN_184E39527:

		if ( != 1)
            goto INSN_184E39538
        endif

		INSN_184E39538:
		  = local15.
		  = local15.
		return

		INSN_184E39582:
		  = local15.
		ulong local16 = 0
		  = local11.

		[instruction error - managed method being called is null]
		  = local16.
		  = local16.

		INSN_184E39681:
		  = local16.
		  = local11.

		[instruction error - managed method being called is null]
		ulong local18 = 0
		  = local18.
		  = local18.
		local13.m_value = local18
		throw new System.NullReferenceException()


