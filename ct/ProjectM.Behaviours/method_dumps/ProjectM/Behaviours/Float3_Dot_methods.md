Type: Float3_Dot


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Float3_Dot
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		Unity.Mathematics.float3 float3 = .ReadFromBlackboard<Unity.Mathematics.float3>()
		System.Single single = float3.z

		Unity.Mathematics.float3 float32 = .ReadFromBlackboard<Unity.Mathematics.float3>()
		System.Single single2 = float32.z
		  = single * .

		context.WriteToBlackboard<System.Single>()
		ulong local9 = 0
		return local9


