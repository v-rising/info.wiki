Type: Presence


	Generated Pseudocode:

	Declaring Type: VivoxUnity.Presence
	System.Void .ctor(VivoxUnity.PresenceStatus status, System.String message)
		this.Status = status
		this.Message = message



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Presence
	System.Boolean Equals(System.Object obj)

		if (obj != 0)

		    System.Type type = .GetType()

		    System.Type type2 = obj.GetType()

		    System.Boolean boolean = System.Type.op_Inequality(type, type2) //(Type left, Type right)

		    if (boolean == False)
		        local9 = obj

		        if (constant22 == local9)
		            local10 = obj
		            System.String message = this.Message

		            [instruction error - managed method being called is null]
		            return constant21
		        endif
                
		        ulong local13 = 0
		        return local13



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Presence
	System.Boolean Equals(VivoxUnity.Presence other)

		if (constant2 != constant1)
		    ulong local2 = 0
		    return local2
		endif
        
		System.String message = this.Message

		[instruction error - managed method being called is null]
		return constant1



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Presence
	System.Int32 GetHashCode()
		System.String message = this.Message

		if (message != 0)

		    System.Int32 hashCode = message.GetHashCode()
		    System.Int64 local3 = constant1 * 397
		    return local3
		endif
        
		System.Int64 local4 = constant1 * 397
		return local4


