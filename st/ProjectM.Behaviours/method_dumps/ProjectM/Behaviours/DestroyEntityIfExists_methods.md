Type: DestroyEntityIfExists


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.DestroyEntityIfExists
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		Unity.Entities.Entity entity = context.ReadFromBlackboard<Unity.Entities.Entity>()

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean != False)
		    EntityCommandBufferSafe/ParallelWriter postUpdateBarrier = jobData.PostUpdateBarrier
		    ulong local6 = 0

		    ProjectM.Shared.DestroyUtility.Destroy()
		else
		    ulong local9 = 0
		    System.Boolean local10 = this.FailIfDoesntExist != local9
		endif
        
		return local10


