Type: TrySetEntityToPrimaryAlertTarget


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TrySetEntityToPrimaryAlertTarget
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		if (constant1 == 0)
		endif
        

		T item = .Item
		  = .

		System.Boolean boolean = .HasComponent()

		if (boolean == False)
            goto INSN_180B6DD71
        endif

		context.WriteToBlackboard<Unity.Entities.Entity>()

		INSN_180B6DD71:
		return 1


