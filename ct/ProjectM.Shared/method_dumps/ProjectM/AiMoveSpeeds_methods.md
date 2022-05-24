Type: AiMoveSpeeds


	Generated Pseudocode:

	Declaring Type: ProjectM.AiMoveSpeeds
	System.Single Get(System.Single value, System.Boolean withVariation)
		ulong local3 = 0

		if (withVariation != False)
		else
		    ulong local5 = 0
		endif
        

		[instruction error - managed method being called is null]

		if ( != 0)
            goto INSN_1827AD419
        endif

		if (local3 > local5)
            goto INSN_1827AD419
        endif
		return local5

		INSN_1827AD419:
		ulong local7 = 0
		return local7



	Generated Pseudocode:

	Declaring Type: ProjectM.AiMoveSpeeds
	System.Single Get(ProjectM.AiMoveSpeed speed, System.Boolean withVariation)

		if (speed != 0)

		    if (speed != 1)

		        if (speed != 2)

		            if (speed == 3)
		                System.Single return = this.Return

		                System.Single single = this.Get(return, withVariation) //(Single value, Boolean withVariation)
		                return single
		            endif
                    
		            System.Single circle = this.Circle

		            System.Single single2 = this.Get(circle, withVariation) //(Single value, Boolean withVariation)
		            return single2
		        endif
                

		        if (withVariation != False)
		        else
		        else
		            ulong local12 = 0

		            if (withVariation != False)
		            else
		                ulong local14 = 0
		            endif
                    
		        endif
                

		        [instruction error - managed method being called is null]

		        if ( != 0)
                    goto INSN_1827AD4D2
                endif

		        if (local12 <= local14)
                    goto INSN_1827AD4D5
                endif

		        INSN_1827AD4D2:
		        ulong local16 = 0

		        INSN_1827AD4D5:
		        return local16
		    endif
            

		    System.String string = System.String.Format()
		    System.ArgumentException argumentException = new System.ArgumentException()

		    argumentException..ctor(string) //(String message)


