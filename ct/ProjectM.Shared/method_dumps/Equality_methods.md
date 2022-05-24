Type: Equality


	Generated Pseudocode:

	Declaring Type: Equality
	static System.Boolean StandardEquals(T this, System.Object& obj)

		if ( == 1)
		endif
        

		if ( == 0)
            goto INSN_182989E08
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if ( != 1)
            goto INSN_182989D31
        endif

		INSN_182989D31:
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local2 = 0

		if (local2 >= il2cppMethodInfo)
            goto INSN_182989D87
        endif
		local2 += local2

		if ( == constant1)
            goto INSN_182989DF0
        endif
		local2 += 1

		INSN_182989D87:
		//UNKNOWN CLASS OFFSET READ HERE
		  = local2.

		INSN_182989DF0:
		 += constant14
		local2 += local2

		INSN_182989E08:
		return local2



	Generated Pseudocode:

	Declaring Type: Equality
	static System.Boolean StandardClassEquals(T this, System.Object& obj)
		System.Boolean local2 = constant1 == 0
		System.Boolean local3 = this == 0

		if (local3 == local2)

		    if (this != 0)

		        if (constant1 != 0)

		            if (local3 != False)
		                  = local3.
		                local2 = local3
		                return local3
		            endif
                    
		        endif
                
		    endif
            


