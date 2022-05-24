Type: Float3_Set


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Float3_Set
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)
		  = this.

		context.WriteToBlackboard<Unity.Mathematics.float3>()
		ulong local4 = 0
		return local4


