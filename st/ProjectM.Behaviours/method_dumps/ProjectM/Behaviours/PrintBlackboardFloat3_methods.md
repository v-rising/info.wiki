Type: PrintBlackboardFloat3


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.PrintBlackboardFloat3
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		Unity.Mathematics.float3 float3 = .ReadFromBlackboard<Unity.Mathematics.float3>()
		System.Single single = float3.z

		System.String string = System.String.Format("{0}", single) //(String format, Object arg0)

		UnityEngine.Debug.Log(string) //(Object message)
		ulong local8 = 0
		return local8


