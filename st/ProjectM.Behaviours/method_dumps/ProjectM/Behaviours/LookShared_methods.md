Type: LookShared


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.LookShared
	static ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		T item = .Item
		  = .
		  = .
		  = .
		  = .

		.set_Item()
		ulong local9 = 0

		ProjectM.Behaviours.BehaviourTreeUtility.SetMoveSpeed(jobData, context, local9) //(BehaviourTreeJobData& jobData, BehaviourTreeExpansionContext& context, Single moveSpeed)
		return 2



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.LookShared
	static ProjectM.Behaviours.BehaviourTreeResult LookAtPosition(Unity.Mathematics.float3 position, System.Boolean succeedOnCompletion, ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		T item = .Item
		  = .

		T item2 = .Item
		System.Single single = position.z

		[instruction error - managed method being called is null]
		  = single.

		[instruction error - managed method being called is null]
		  = .

		System.Single single2 = UnityEngine.Vector3.Angle()

		if (succeedOnCompletion != False)
		else

		    T item3 = .Item
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .

		    [instruction error - managed method being called is null]
		      = .
		    System.Int64 local20 = 1

		    if (local20 != 0)

		        [instruction error - managed method being called is null]
		          = local20.
		          = local22 * .
		    endif
            
		    System.Single single3 = position.z
		    ulong local28 = 0

		    .SetAllAimPositions()
		    Unity.Entities.Entity subject = context.Subject

		    .set_Item(subject, local28) //(Entity entity, T value)
		    System.Int64 local30 = 2
		endif
        
		return local30


