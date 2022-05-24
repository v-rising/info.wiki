Type: PrintBlackboardBool


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.PrintBlackboardBool
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		System.Boolean boolean = context.ReadFromBlackboard<System.Boolean>()

		System.String string = System.String.Format("{0}", boolean) //(String format, Object arg0)

		UnityEngine.Debug.Log(string) //(Object message)
		ulong local7 = 0
		return local7


