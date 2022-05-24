Type: PrintBlackboardFloat


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.PrintBlackboardFloat
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		System.Single single = context.ReadFromBlackboard<System.Single>()

		System.String string = System.String.Format("{0}", "{0}") //(String format, Object arg0)

		UnityEngine.Debug.Log(string) //(Object message)
		ulong local7 = 0
		return local7


