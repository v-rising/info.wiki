Type: ClearAggro


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.ClearAggro
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)
		Unity.Entities.Entity subject = context.Subject
		ulong local4 = 0

		System.Boolean boolean = .HasComponent(subject) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item
		    Unity.Entities.Entity subject2 = context.Subject

		    T item3 = .Item
		      = .
		      = .
		      = .
		      = .

		    ProjectM.AggroUtility.ClearAggro()
		    Unity.Entities.Entity subject3 = context.Subject

		    .set_Item(subject3, subject2) //(Entity entity, T value)
		endif
        
		ulong local15 = 0
		return local15


