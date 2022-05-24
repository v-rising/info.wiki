Type: CallbackIdentities


	Generated Pseudocode:

	Declaring Type: Steamworks.CallbackIdentities
	static System.Int32 GetCallbackIdentity(System.Type callbackStruct)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'CallbackIdentityAttribute' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		ulong local3 = 0

		System.Object[] customAttributes = callbackStruct.GetCustomAttributes(typeFromHandle, local3) //(Type attributeType, Boolean inherit)
		System.Int32 length = customAttributes.Length

		if (length > 0)
		    System.Object local6 = customAttributes[0]
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE

		    if ("{il2cpp array field local4->}" == CallbackIdentityAttribute)
		    else
		        ulong local7 = 0
		    endif
            

		    if (local6 == 0)
                goto INSN_1837523A8
            endif
		    //UNKNOWN CLASS OFFSET READ HERE

		    if ( != CallbackIdentityAttribute)
                goto INSN_18375236D
            endif

		    INSN_18375236D:
		    ulong local9 = 0

		    if (local6 == 0)
                goto INSN_18375239F
            endif
		      = local6.
		    return local9
		    throw new System.NullReferenceException()
		endif
        
		throw new System.NullReferenceException()

		System.String string = System.String.Concat()
		System.Exception exception = new System.Exception()

		exception..ctor(string) //(String message)


