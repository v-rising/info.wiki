Type: HasPath


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.HasPath
	System.Boolean Evaluate(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)
		Unity.Entities.Entity subject = context.Subject
		ulong local4 = 0

		System.Boolean boolean = .HasComponent(subject) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Int32 length = .Length
		    System.Boolean local10 = length > 0
		    return local10
		endif
        
		ulong local11 = 0
		return local11


