Type: DamageTaken


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.DamageTaken
	System.Boolean Evaluate(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		T item = .Item
		ulong local5 = 0
		ulong local6 = 0
		ulong local7 = 0

		[instruction error - managed method being called is null]
		ulong local8 = 0

		if ( > local8)

		    T item2 = .Item
		      = .

		    [instruction error - managed method being called is null]

		    if (item2 == 0)

		        if (item2 <= 0)
		        endif
                
		        local8 += 1
		        local8 += 8

		        if (local7 <= local6)
                    goto INSN_18103AB80
                endif

		        if (constant21 == 0)
                    goto INSN_18103AB5F
                endif

		        context.WriteToBlackboard<System.Single>()

		        INSN_18103AB5F:

		        if (this.SourceRegister == 0)
                    goto INSN_18103AB7C
                endif

		        context.WriteToBlackboard<Unity.Entities.Entity>()

		        INSN_18103AB7C:
		    else
		        ulong local18 = 0
		    endif
            
		    return local18


