Type: User


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.User
	System.String ToString()
		System.String[] local1 = new System.String[5]

		if ("User{" != 0)

		    if ("User{" == 0)
                goto INSN_180FE9461
            endif
		endif
        
		local1[0] = "User{"

		System.String string = this.ToString()

		if (string == 0)
            goto INSN_180FE935D
        endif

		if (string == 0)
            goto INSN_180FE9481
        endif

		INSN_180FE935D:
		local1[1] = string

		if (", " == 0)
            goto INSN_180FE93A1
        endif

		if (", " == 0)
            goto INSN_180FE94A1
        endif

		INSN_180FE93A1:
		local1[2] = ", "

		System.String string2 = .ToString()

		if (string2 == 0)
            goto INSN_180FE93E5
        endif

		if (string2 == 0)
            goto INSN_180FE94C1
        endif

		INSN_180FE93E5:
		local1[3] = string2

		if ("}" == 0)
            goto INSN_180FE9429
        endif

		if ("}" == 0)
            goto INSN_180FE94E1
        endif

		INSN_180FE9429:
		local1[4] = "}"

		System.String string3 = System.String.Concat(local1) //(String[] values)
		return string3
		throw new System.NullReferenceException()

		INSN_180FE9461:

		INSN_180FE9481:

		INSN_180FE94A1:

		INSN_180FE94C1:

		INSN_180FE94E1:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.User
	static ProjectM.Network.User get_Empty()
		il2cppMethodInfo. = 0
		il2cppMethodInfo. = 0
		il2cppMethodInfo. = 0
		il2cppMethodInfo. = 0
		il2cppMethodInfo. = 0
		il2cppMethodInfo. = 0
		il2cppMethodInfo. = 0
		il2cppMethodInfo. = 0
		return il2cppMethodInfo



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.User
	System.Boolean Equals(ProjectM.Network.User other)

		if (constant1 != constant2)
		    ulong local2 = 0
		    return local2
		endif
        
		System.Boolean local3 = constant3 == this.Generation
		return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.User
	static System.Boolean op_Inequality(ProjectM.Network.User user1, ProjectM.Network.User user2)

		if (constant1 != constant2)
		    return True
		endif
        
		System.Boolean local2 = constant4 != user1.Generation
		return local2



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.User
	static System.Boolean op_Equality(ProjectM.Network.User user1, ProjectM.Network.User user2)

		if (constant1 != constant2)
		    ulong local2 = 0
		    return local2
		endif
        
		System.Boolean local3 = constant3 == user1.Generation
		return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.User
	System.Boolean Equals(System.Object obj)

		if (obj != 0)

		    if (obj != 0)
		        local3 = obj

		        if (local3 == constant10)
		            local4 = obj
		            System.Boolean local5 = local4 == this.Generation
		            return local5
		        endif
                
		        ulong local6 = 0
		        return local6



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.User
	System.Int32 GetHashCode()

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		System.Int64 local3 = constant1 * 37
		 += local3
		return 


