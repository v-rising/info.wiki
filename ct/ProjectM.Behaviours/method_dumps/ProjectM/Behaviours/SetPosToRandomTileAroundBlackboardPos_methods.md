Type: SetPosToRandomTileAroundBlackboardPos


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.SetPosToRandomTileAroundBlackboardPos
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		Unity.Mathematics.float3 float3 = .ReadFromBlackboard<Unity.Mathematics.float3>()
		System.Single single = float3.z

		System.Boolean boolean = ProjectM.Behaviours.BehaviourTreeUtility.TryGetRandomTileInArea()

		if (boolean == False)
		    return 1
		endif
        
		ProjectM.Behaviours.SharedField`1<Unity.Mathematics.float3> outRegister = this.OutRegister

		Unity.Mathematics.float3 float32 = Float2Extensions.Float3FromXz()
		System.Int32 local16 = outRegister.BlackboardIndex
		System.Single single2 = float32.z

		context.WriteToBlackboard<Unity.Mathematics.float3>()
		ulong local18 = 0
		return local18


