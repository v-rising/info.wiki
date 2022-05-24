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
		ulong local1 = 0
		ulong local2 = 0

		earlyInitFunction..ctor(local2, {'CreateJobReflectionData' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ulong local3 = 0

		Unity.Jobs.EarlyInitHelpers.AddEarlyInitFunction(earlyInitFunction) //(EarlyInitFunction f)
		return
		ulong local4 = 0
		ulong local5 = 0

		..ctor(local3) //(RigidTransform transform)

		if (local1 != 0)
		    System.Int32 0 = 0
		    //UNKNOWN CLASS OFFSET READ HERE
		      = local4.
		      = local4.
		      = local4.
		    //UNKNOWN CLASS OFFSET READ HERE
		      = .
		      = .
		      = .

		    Unity.Mathematics.float4x4 float4x4 = Unity.Mathematics.math.mul()
		    Unity.Mathematics.float4 float4 = float4x4.c1
		    earlyInitFunction. = constant37
		    earlyInitFunction.method_ptr = float4
		else
		    earlyInitFunction. = local4
		    earlyInitFunction.method_ptr = local4
		endif
        
		earlyInitFunction.m_target = local4
		earlyInitFunction.delegate_trampoline = local4
		return
		earlyInitFunction. = 0
		earlyInitFunction.method_ptr = local3
		earlyInitFunction. = 
		earlyInitFunction. = constant39
		earlyInitFunction. = constant40
		earlyInitFunction. = 0
		  = local3.
		  = local5.
		  = local5.
		  = local3.
		return


