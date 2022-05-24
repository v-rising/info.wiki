Type: PrintBlackboardFloat2


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.PrintBlackboardFloat2
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		Unity.Mathematics.float2 float2 = context.ReadFromBlackboard<Unity.Mathematics.float2>()

		System.String string = System.String.Format("{0}", float2) //(String format, Object arg0)

		UnityEngine.Debug.Log(string) //(Object message)
		ulong local7 = 0
		return local7


