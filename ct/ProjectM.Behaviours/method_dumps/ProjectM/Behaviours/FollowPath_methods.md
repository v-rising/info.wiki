Type: FollowPath


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.FollowPath
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		T item = .Item
		  = .
		  = .
		  = .
		  = .

		.set_Item()

		if (constant18 != 0)

		    Unity.Entities.Entity entity = context.ReadFromBlackboard<Unity.Entities.Entity>()
		    ulong local8 = 0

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

		        T item2 = .Item
		          = .
		          = .
		          = .
		          = .

		        .set_Item()
		        return 2
		    endif
            
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.FollowPath
	ProjectM.Behaviours.BehaviourTreeResult Tick(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)
		ulong local4 = 0

		T item = .Item
		  = .
		  = .
		  = .
		  = .

		.set_Item()

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Int32 length = .Length

		if (length != 0)
		else

		    this.Cleanup(context, jobData) //(BehaviourTreeExpansionContext& context, BehaviourTreeJobData& jobData)
		    ulong local15 = 0
		endif
        
		return local15



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.FollowPath
	System.Void Abort(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		this.Cleanup(context, jobData) //(BehaviourTreeExpansionContext& context, BehaviourTreeJobData& jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.FollowPath
	System.Void Cleanup(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)
		ulong local4 = 0

		T item = .Item
		  = .
		  = .
		  = .
		  = .

		.set_Item()

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		.Clear()
		return


