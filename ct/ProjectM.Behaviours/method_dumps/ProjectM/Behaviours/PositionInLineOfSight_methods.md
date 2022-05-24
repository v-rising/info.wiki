Type: PositionInLineOfSight


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.PositionInLineOfSight
	System.Boolean Evaluate(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		Unity.Mathematics.float3 float3 = .ReadFromBlackboard<Unity.Mathematics.float3>()
		System.Single single = float3.z

		T item = .Item
		  = .

		System.Boolean boolean = ProjectM.Behaviours.BehaviourTreeUtility.LineOfSight()
		return boolean


