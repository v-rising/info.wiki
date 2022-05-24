Type: PrintBlackboardInt


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.PrintBlackboardInt
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		System.Int32 int32 = context.ReadFromBlackboard<System.Int32>()

		System.String string = System.String.Format("{0}", int32) //(String format, Object arg0)

		UnityEngine.Debug.Log(string) //(Object message)
		ulong local7 = 0
		return local7


