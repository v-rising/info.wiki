Type: CopyFloat3


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.CopyFloat3
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		Unity.Mathematics.float3 float3 = .ReadFromBlackboard<Unity.Mathematics.float3>()
		System.Single single = float3.z

		context.WriteToBlackboard<Unity.Mathematics.float3>()
		ulong local6 = 0
		return local6


