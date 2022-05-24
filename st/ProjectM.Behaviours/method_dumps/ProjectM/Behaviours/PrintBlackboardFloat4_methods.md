Type: PrintBlackboardFloat4


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.PrintBlackboardFloat4
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		Unity.Mathematics.float4 float4 = .ReadFromBlackboard<Unity.Mathematics.float4>()

		System.String string = System.String.Format("{0}", float4) //(String format, Object arg0)

		UnityEngine.Debug.Log(string) //(Object message)
		ulong local8 = 0
		return local8


