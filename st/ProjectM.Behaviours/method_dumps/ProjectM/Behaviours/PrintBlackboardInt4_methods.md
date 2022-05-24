Type: PrintBlackboardInt4


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.PrintBlackboardInt4
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		Unity.Mathematics.int4 int4 = .ReadFromBlackboard<Unity.Mathematics.int4>()

		System.String string = System.String.Format("{0}", int4) //(String format, Object arg0)

		UnityEngine.Debug.Log(string) //(Object message)
		ulong local8 = 0
		return local8


