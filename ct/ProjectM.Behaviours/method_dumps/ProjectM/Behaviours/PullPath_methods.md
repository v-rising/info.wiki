Type: PullPath


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.PullPath
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		Unity.Entities.Entity entity = context.ReadFromBlackboard<Unity.Entities.Entity>()
		ulong local4 = 0

		[instruction error - managed method being called is null]

		context.WriteToBlackboard<Unity.Entities.Entity>()

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean != False)
		      = jobData.
		      = jobData.
		    Unity.Entities.BufferFromEntity`1<ProjectM.Pathfinding.UnsmoothedPathBuffer> getUnsmoothedPathBuffer = jobData.GetUnsmoothedPathBuffer
		      = jobData.
		    Unity.Entities.BufferFromEntity`1<ProjectM.Pathfinding.PathBuffer> getPathBuffer = jobData.GetPathBuffer
		      = jobData.

		    ProjectM.Pathfinding.PathfindingUtility.CopyPath()

		    T item = .Item
		      = .
		      = .
		      = .
		      = .

		    .set_Item()
		else
		endif
        
		return 1


