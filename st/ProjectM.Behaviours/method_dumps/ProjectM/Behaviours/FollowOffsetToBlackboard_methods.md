Type: FollowOffsetToBlackboard


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.FollowOffsetToBlackboard
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)
		Unity.Entities.Entity subject = context.Subject

		System.Boolean boolean = .HasComponent(subject) //(Entity entity)

		if (boolean != False)

		    T item = .Item
		      = .

		    Unity.Mathematics.float3 float3 = Float2Extensions.Float3FromXz()
		    System.Single single = float3.z

		    context.WriteToBlackboard<Unity.Mathematics.float3>()
		else
		endif
        
		return 1


