Type: __JobReflectionRegistrationOutput__3171119102


	Generated Pseudocode:

	Declaring Type: __JobReflectionRegistrationOutput__3171119102
	static System.Void CreateJobReflectionData()

		Unity.Entities.JobChunkExtensions.EarlyJobInit<Gameplay.Systems.BuffByItemCategoryCountSystem/Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>()

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'<>c__DisplayClass_OnUpdate_LambdaJob0' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Jobs.EarlyInitHelpers.JobReflectionDataCreationFailed()

		Unity.Entities.JobChunkExtensions.EarlyJobInit<ProjectM.AggroSystem_HealthListener/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'<>c__DisplayClass_OnUpdate_LambdaJob0' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Jobs.EarlyInitHelpers.JobReflectionDataCreationFailed()

		Unity.Entities.JobChunkExtensions.EarlyJobInit<ProjectM.AiDamageTakenEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()

		System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'<>c__DisplayClass_OnUpdate_LambdaJob0' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Jobs.EarlyInitHelpers.JobReflectionDataCreationFailed()

		Unity.Entities.JobChunkExtensions.EarlyJobInit<ProjectM.AiDamageTakenEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1>()

		System.Type typeFromHandle4 = System.Type.GetTypeFromHandle({'<>c__DisplayClass_OnUpdate_LambdaJob1' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Jobs.EarlyInitHelpers.JobReflectionDataCreationFailed()

		Unity.Entities.JobChunkExtensions.EarlyJobInit<ProjectM.AlertAlliesOnDeathSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()



	Generated Pseudocode:

	Declaring Type: __JobReflectionRegistrationOutput__3171119102
	static System.Void EarlyInit()
		Unity.Jobs.EarlyInitHelpers/EarlyInitFunction earlyInitFunction = new Unity.Jobs.EarlyInitHelpers/EarlyInitFunction()
		ulong local2 = 0

		earlyInitFunction..ctor(local2, {'CreateJobReflectionData' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Unity.Jobs.EarlyInitHelpers.AddEarlyInitFunction(earlyInitFunction) //(EarlyInitFunction f)
		return


