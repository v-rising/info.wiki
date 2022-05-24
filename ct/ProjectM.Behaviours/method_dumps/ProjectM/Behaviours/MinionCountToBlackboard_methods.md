Type: MinionCountToBlackboard


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.MinionCountToBlackboard
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)
		Unity.Entities.Entity subject = context.Subject
		ulong local4 = 0

		System.Boolean boolean = .HasComponent(subject) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Int32 length = .Length
		else
		endif
        

		context.WriteToBlackboard<System.Int32>()
		ulong local11 = 0
		return local11


