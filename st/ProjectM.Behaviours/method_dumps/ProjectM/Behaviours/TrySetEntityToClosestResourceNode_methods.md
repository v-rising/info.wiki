Type: TrySetEntityToClosestResourceNode


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TrySetEntityToClosestResourceNode
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)
		ulong local4 = 0

		T item = .Item
		ulong local6 = 0
		  = .

		Unity.Collections.NativeList`1<ProjectM.CastResult> nativeList = .OverlappingCircleSortedClosestFirst()

		System.Int32 length = .Length

		if (length > 0)

		    T item2 = .Item

		    System.Boolean boolean = .HasComponent()

		    if (boolean != False)

		        ProjectM.AiPointOfInterest item3 = .Item

		        if (item3 == 0)
                    goto INSN_180B6CE7B
                endif
		    endif
            
		    local6 += 1

		    System.Int32 length2 = .Length
		endif
        
		return 1

		INSN_180B6CE7B:

		context.WriteToBlackboard<Unity.Entities.Entity>()


