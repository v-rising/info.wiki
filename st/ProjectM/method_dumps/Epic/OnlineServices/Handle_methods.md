Type: Handle


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Handle
	System.IntPtr get_InnerHandle()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField
		return InnerHandle



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Handle
	System.Void set_InnerHandle(System.IntPtr value)
		this.<InnerHandle>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Handle
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Handle
	System.Void .ctor(System.IntPtr innerHandle)

		base..ctor()
		this.<InnerHandle>k__BackingField = innerHandle
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Handle
	System.Boolean Equals(System.Object obj)

		if (obj == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		System.Boolean boolean = this.Equals()
		return boolean



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Handle
	System.Int32 GetHashCode()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		[instruction error - managed method being called is null]
		return InnerHandle



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Handle
	System.Boolean Equals(Epic.OnlineServices.Handle other)

		System.Type type = base.GetType()

		System.Type type2 = other.GetType()

		System.Boolean boolean = System.Type.op_Inequality(type, type2) //(Type left, Type right)

		if (boolean == False)
		    System.IntPtr InnerHandle = other.<InnerHandle>k__BackingField
		    System.IntPtr InnerHandle2 = this.<InnerHandle>k__BackingField

		    System.Boolean boolean2 = InnerHandle2.Equals(InnerHandle) //(Object obj)
		    return boolean2
		    return True
		endif
        
		ulong local12 = 0
		return local12



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Handle
	static System.Boolean op_Equality(Epic.OnlineServices.Handle lhs, Epic.OnlineServices.Handle rhs)

		if (lhs != 0)

		    System.Boolean boolean = lhs.Equals(rhs) //(Handle other)
		    return boolean
		endif
        
		System.Boolean local4 = rhs == 0
		return local4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Handle
	static System.Boolean op_Inequality(Epic.OnlineServices.Handle lhs, Epic.OnlineServices.Handle rhs)

		if (lhs != 0)

		    System.Boolean boolean = lhs.Equals(rhs) //(Handle other)
		    return boolean
		endif
        
		System.Boolean local4 = rhs == 0
		return local4


