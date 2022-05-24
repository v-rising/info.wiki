Type: __JobReflectionRegistrationOutput__2199629050


	Generated Pseudocode:

	Declaring Type: __JobReflectionRegistrationOutput__2199629050
	static System.Void CreateJobReflectionData()

		Unity.Entities.JobChunkExtensions.EarlyJobInit<ProjectM.ShowPathfindingTilesSystem/ShowPathfindingTilesJob>()

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'ShowPathfindingTilesJob' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Jobs.EarlyInitHelpers.JobReflectionDataCreationFailed()

		Unity.Entities.JobChunkExtensions.EarlyJobInit<ProjectM.ShowPathfindingTilesSystem/ShowPathfindingTilesJob>()

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'PathfindingJob' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Jobs.EarlyInitHelpers.JobReflectionDataCreationFailed()

		Unity.Entities.JobChunkExtensions.EarlyJobInit<ProjectM.Pathfinding.PathRequestDestroySystem/ProjectM.Pathfinding.<>c__DisplayClass_OnUpdate_LambdaJob0>()

		System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'<>c__DisplayClass_OnUpdate_LambdaJob0' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Jobs.EarlyInitHelpers.JobReflectionDataCreationFailed()

		Unity.Entities.JobChunkExtensions.EarlyJobInit<ProjectM.Pathfinding.RoadPathfindingSystem/RoadPathfindingJob>()

		System.Type typeFromHandle4 = System.Type.GetTypeFromHandle({'RoadPathfindingJob' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Jobs.EarlyInitHelpers.JobReflectionDataCreationFailed()
		return
		return



	Generated Pseudocode:

	Declaring Type: __JobReflectionRegistrationOutput__2199629050
	static System.Void EarlyInit()
		Unity.Jobs.EarlyInitHelpers/EarlyInitFunction earlyInitFunction = new Unity.Jobs.EarlyInitHelpers/EarlyInitFunction()
		ulong local2 = 0

		earlyInitFunction..ctor(local2, {'CreateJobReflectionData' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Unity.Jobs.EarlyInitHelpers.AddEarlyInitFunction(earlyInitFunction) //(EarlyInitFunction f)
		return


