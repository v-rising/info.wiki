Type: IsBehind


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.IsBehind
	System.Boolean Evaluate(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		Unity.Mathematics.float3 float3 = .ReadFromBlackboard<Unity.Mathematics.float3>()
		System.Single single = float3.z

		Unity.Mathematics.float3 float32 = .ReadFromBlackboard<Unity.Mathematics.float3>()
		System.Single single2 = float32.z

		Unity.Mathematics.float3 float33 = .ReadFromBlackboard<Unity.Mathematics.float3>()
		System.Single single3 = float33.z
		  = single * .
		ulong local11 = 0
		return single3


