Type: ApproachPosition


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.ApproachPosition
	ProjectM.Behaviours.BehaviourTreeResult Tick(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		T item = .Item
		  = .

		Unity.Mathematics.float3 float3 = .ReadFromBlackboard<Unity.Mathematics.float3>()
		System.Single single = float3.z
		ulong local9 = 0

		if (this.SucceedOnTargetReached != False)
		    System.Single targetMaxDistance = this.TargetMaxDistance

		    this.Cleanup(context, jobData) //(BehaviourTreeExpansionContext& context, BehaviourTreeJobData& jobData)
		else

		    T item2 = .Item
		      = .

		    T item3 = .Item
		    System.Single targetGoalDistance = this.TargetGoalDistance
		      = .
		      = .
		      = .
		      = .
		    ulong local22 = 0

		    if (targetGoalDistance < local22)
		        targetGoalDistance = local18
		        System.Single local24 = targetGoalDistance * 0.5
		    endif
            

		    .set_Item()

		    .set_Item()
		endif
        
		return 2



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.ApproachPosition
	System.Void Abort(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		this.Cleanup(context, jobData) //(BehaviourTreeExpansionContext& context, BehaviourTreeJobData& jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.ApproachPosition
	ProjectM.Behaviours.BehaviourTreeResult Exit(ProjectM.Behaviours.BehaviourTreeResult result, ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)
		System.Int32 local4 = result.value__

		this.Cleanup(context, jobData) //(BehaviourTreeExpansionContext& context, BehaviourTreeJobData& jobData)
		return local4



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.ApproachPosition
	System.Void Cleanup(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		T item = .Item
		  = .
		  = .
		  = .
		  = .

		.set_Item()
		return


