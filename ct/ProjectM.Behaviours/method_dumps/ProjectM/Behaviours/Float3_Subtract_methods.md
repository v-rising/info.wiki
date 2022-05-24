Type: Float3_Subtract


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Float3_Subtract
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		if (constant1 == 0)
		endif
        

		Unity.Mathematics.float3 float3 = .ReadFromBlackboard<Unity.Mathematics.float3>()
		System.Single single = float3.z

		Unity.Mathematics.float3 float32 = .ReadFromBlackboard<Unity.Mathematics.float3>()
		System.Single single2 = float32.z

		context.WriteToBlackboard<Unity.Mathematics.float3>()
		ulong local9 = 0
		return local9


