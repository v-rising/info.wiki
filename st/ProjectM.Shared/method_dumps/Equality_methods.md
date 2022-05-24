Type: Equality


	Generated Pseudocode:

	Declaring Type: Equality
	static System.Boolean StandardEquals(T this, System.Object& obj)

		if ( == 1)
		endif
        

		if ( == 0)
            goto INSN_180F759E8
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if ( != 1)
            goto INSN_180F75911
        endif

		INSN_180F75911:
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local2 = 0

		if (local2 >= il2cppMethodInfo)
            goto INSN_180F75967
        endif
		local2 += local2

		if ( == constant1)
            goto INSN_180F759D0
        endif
		local2 += 1

		INSN_180F75967:
		//UNKNOWN CLASS OFFSET READ HERE
		  = local2.

		INSN_180F759D0:
		 += constant14
		local2 += local2

		INSN_180F759E8:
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
            


