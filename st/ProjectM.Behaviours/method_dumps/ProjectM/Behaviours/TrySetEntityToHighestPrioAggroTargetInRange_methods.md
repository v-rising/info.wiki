Type: TrySetEntityToHighestPrioAggroTargetInRange


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TrySetEntityToHighestPrioAggroTargetInRange
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)
		ulong local4 = 0

		T item = .Item
		  = .

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item
		ulong local8 = 0

		System.Int32 length = .Length

		if (length > 0)

		    T item3 = .Item
		      = .

		    T item4 = .Item
		      = .

		    if (constant26 > constant16)
                goto INSN_180B6D9D1
            endif
		    local8 += 1

		    System.Int32 length2 = .Length
		endif
        
		return 1

		INSN_180B6D9D1:

		context.WriteToBlackboard<Unity.Entities.Entity>()


