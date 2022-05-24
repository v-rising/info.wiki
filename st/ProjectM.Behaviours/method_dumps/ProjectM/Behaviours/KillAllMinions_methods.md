Type: KillAllMinions


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.KillAllMinions
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)
		Unity.Entities.Entity subject = context.Subject
		ulong local4 = 0

		System.Boolean boolean = .HasComponent(subject) //(Entity entity)

		if (boolean != False)
		    Unity.Entities.Entity subject2 = context.Subject

		    Unity.Entities.Entity entity = .CreateEntity()

		    .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		    [instruction error - managed method being called is null]
		endif
        
		ulong local12 = 0
		return local12


