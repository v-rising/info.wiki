Type: RemoveEntityFromAggroLists


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.RemoveEntityFromAggroLists
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)
		ulong local3 = 0

		Unity.Entities.Entity entity = context.ReadFromBlackboard<Unity.Entities.Entity>()

		T item = context.Item
		  = .
		  = .
		  = .
		  = .

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item
		ulong local11 = 0

		System.Int32 length = .Length

		if (length > 0)

		    T item3 = .Item
		      = .

		    [instruction error - managed method being called is null]

		    if (item3 == 0)
		        local11 += 1

		        System.Int32 length2 = .Length
		    else

		        .RemoveAt(local11) //(Int32 index)

		        [instruction error - managed method being called is null]

		        if (item3 != 0)
		            ulong local18 = 0

		            [instruction error - managed method being called is null]

		            [instruction error - managed method being called is null]
		              = .
		        endif
                

		        Unity.Entities.DynamicBuffer`1<T> item4 = .Item

		        System.Int32 length3 = .Length

		        if (length3 <= 0)
                    goto INSN_180CFC213
                endif

		        T item5 = .Item

		        [instruction error - managed method being called is null]

		        if (item5 != 0)
                    goto INSN_180CFC1A0
                endif
		        local11 += 1

		        System.Int32 length4 = .Length

		        INSN_180CFC1A0:

		        .RemoveAt(local11) //(Int32 index)

		        [instruction error - managed method being called is null]

		        if (length4 == 0)
                    goto INSN_180CFC213
                endif
		        ulong local28 = 0

		        [instruction error - managed method being called is null]
		        ulong local29 = 0

		        [instruction error - managed method being called is null]
		          = length4.

		        INSN_180CFC213:
		        Unity.Entities.Entity subject = context.Subject

		        .set_Item(subject, local29) //(Entity entity, T value)
		        ulong local32 = 0
		        return local32


