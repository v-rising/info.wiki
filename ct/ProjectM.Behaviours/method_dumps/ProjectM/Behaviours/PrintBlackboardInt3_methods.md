Type: PrintBlackboardInt3


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.PrintBlackboardInt3
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		Unity.Mathematics.int3 int3 = .ReadFromBlackboard<Unity.Mathematics.int3>()
		System.Int32 int32 = int3.z

		System.String string = System.String.Format("{0}", int32) //(String format, Object arg0)

		UnityEngine.Debug.Log(string) //(Object message)
		ulong local8 = 0
		return local8


