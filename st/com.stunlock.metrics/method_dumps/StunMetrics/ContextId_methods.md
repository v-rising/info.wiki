Type: ContextId


	Generated Pseudocode:

	Declaring Type: StunMetrics.ContextId
	System.UInt32 get_Index()
		  = this.
		return 



	Generated Pseudocode:

	Declaring Type: StunMetrics.ContextId
	System.Byte get_Generation()
		  = this.
		return 



	Generated Pseudocode:

	Declaring Type: StunMetrics.ContextId
	static StunMetrics.ContextId get_Empty()
		ulong local0 = 0
		il2cppMethodInfo. = local0
		return il2cppMethodInfo



	Generated Pseudocode:

	Declaring Type: StunMetrics.ContextId
	System.Void .ctor(StunMetrics.DataId dataId)
		System.Byte generation = dataId.Generation
		this. = generation
		return



	Generated Pseudocode:

	Declaring Type: StunMetrics.ContextId
	static System.Boolean op_Equality(StunMetrics.ContextId a, StunMetrics.ContextId b)
		  = b.
		  = a.

		if (constant1 != constant2)
		    ulong local2 = 0
		    return local2
		endif
        
		  = b.
		  = a.
		System.Boolean local5 =  == constant1
		return local5



	Generated Pseudocode:

	Declaring Type: StunMetrics.ContextId
	System.Boolean Equals(System.Object obj)

		if (obj == 0)
		    ulong local2 = 0
		    return local2
		endif
        
		local3 = obj
		  = this.

		if (constant10 == constant11)
		    local4 = obj
		      = this.
		    System.Boolean local5 =  == local4
		    return local5



	Generated Pseudocode:

	Declaring Type: StunMetrics.ContextId
	System.Boolean Equals(StunMetrics.ContextId id)
		  = id.
		  = this.

		if (constant1 != constant2)
		    ulong local2 = 0
		    return local2
		endif
        
		  = id.
		  = this.
		System.Boolean local5 =  == constant1
		return local5



	Generated Pseudocode:

	Declaring Type: StunMetrics.ContextId
	System.Int32 GetHashCode()
		  = this.
		return 



	Generated Pseudocode:

	Declaring Type: StunMetrics.ContextId
	System.String ToString()

		System.String string = this.ToString()
		return string


