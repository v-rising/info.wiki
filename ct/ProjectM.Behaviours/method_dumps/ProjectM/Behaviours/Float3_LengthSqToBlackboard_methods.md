Type: Float3_LengthSqToBlackboard


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Float3_LengthSqToBlackboard
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		Unity.Mathematics.float3 float3 = .ReadFromBlackboard<Unity.Mathematics.float3>()
		System.Single single = float3.z
		  = single * .

		context.WriteToBlackboard<System.Single>()
		ulong local6 = 0
		return local6


