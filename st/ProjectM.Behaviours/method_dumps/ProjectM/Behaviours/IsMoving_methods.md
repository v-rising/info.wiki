Type: IsMoving


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.IsMoving
	System.Boolean Evaluate(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		T item = .Item
		  = .

		Unity.Mathematics.float2 float2 = context.ReadFromBlackboard<Unity.Mathematics.float2>()

		context.WriteToBlackboard<Unity.Mathematics.float2>()
		return True


