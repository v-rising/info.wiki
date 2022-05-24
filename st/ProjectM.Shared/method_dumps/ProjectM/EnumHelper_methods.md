Type: EnumHelper


	Generated Pseudocode:

	Declaring Type: ProjectM.EnumHelper
	static T GetAttributeOfType(System.Enum enumVal)

		System.Type type = enumVal.GetType()

		System.String string = enumVal.ToString()

		System.Reflection.MemberInfo[] member = type.GetMember(string) //(String name)
		System.Reflection.MemberInfo local6 = member[0]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle()
		ulong local9 = 0

		System.Object[] customAttributes = local6.GetCustomAttributes(typeFromHandle, local9) //(Type attributeType, Boolean inherit)
		System.Int32 length = customAttributes.Length

		if (length != 0)
		    System.Object local12 = customAttributes[0]

		    if (local12 != 0)

		        if (customAttributes == 0)
                    goto INSN_1819CB5B5
                endif
		    else
		        ulong local13 = 0
		    endif
            
		    return local13
		    throw new System.NullReferenceException()

		    INSN_1819CB5B5:


