Type: PrintBlackboardInt2


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.PrintBlackboardInt2
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		Unity.Mathematics.int2 int2 = context.ReadFromBlackboard<Unity.Mathematics.int2>()

		System.String string = System.String.Format("{0}", int2) //(String format, Object arg0)

		UnityEngine.Debug.Log(string) //(Object message)
		ulong local7 = 0
		return local7


