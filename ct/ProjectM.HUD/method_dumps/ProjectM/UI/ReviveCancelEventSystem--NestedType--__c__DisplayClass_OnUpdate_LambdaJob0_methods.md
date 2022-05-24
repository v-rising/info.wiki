Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ReviveCancelEventSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.GiveUpReviveEvent& giveProgression, ProjectM.Network.FromCharacter& fromCharacter)
		ulong local4 = 0

		Unity.Entities.EntityManager entityManager = .EntityManager
		Unity.Entities.Entity character = fromCharacter.Character

		System.Boolean boolean = EntityManagerExtensions.TryGetBuffer<ProjectM.AttachedBuffer>(entityManager, character, local4) //(EntityManager entityManager, Entity entity, DynamicBuffer`1& buffer)

		if (boolean != False)
		    ulong local11 = 0

		    System.Int32 length = .Length

		    if (length > 0)

		        T item = .Item
		          = .

		        Unity.Entities.EntityManager entityManager2 = .EntityManager

		        System.Boolean boolean2 = .HasComponent<ProjectM.ReviveCancelBuff>()

		        Unity.Entities.EntityManager entityManager3 = .EntityManager

		        System.Boolean boolean3 = .HasComponent<ProjectM.BlockFeedBuff>()
		        local11 += 1

		        System.Int32 length2 = .Length

		        if (1 != 0)

		            if (1 == 0)

		                Unity.Entities.EntityManager entityManager4 = .EntityManager

		                ProjectM.StatChangeSystem.KillOrDestroyEntity()
		            endif
                    

		            Unity.Entities.EntityManager entityManager5 = .EntityManager

		            .DestroyEntity(entity) //(Entity entity)
		            return
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ReviveCancelEventSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.UI.ReviveCancelEventSystem/<>c__DisplayClass2_0& displayClass)
		this.<>4__this = constant1
		System.Double serverTime = displayClass.serverTime
		this.serverTime = serverTime
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ReviveCancelEventSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.UI.ReviveCancelEventSystem/<>c__DisplayClass2_0& displayClass)
		displayClass.<>4__this = constant1
		System.Double serverTime = this.serverTime
		displayClass.serverTime = serverTime
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ReviveCancelEventSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.ReviveCancelEventSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ReviveCancelEventSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.UI.ReviveCancelEventSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.ReviveCancelEventSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		ProjectM.Network.GiveUpReviveEvent giveUpReviveEvent = .For()

		T t = .For()

		ProjectM.UI.ReviveCancelEventSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.ReviveCancelEventSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_OnUpdate_LambdaJob0.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ReviveCancelEventSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 88 = 88
		ulong local4 = 0

		ProjectM.UI.ReviveCancelEventSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.UI.ReviveCancelEventSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ReviveCancelEventSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.UI.ReviveCancelEventSystem componentSystem, ProjectM.UI.ReviveCancelEventSystem/<>c__DisplayClass2_0& displayClass)
		this.<>4__this = constant1
		System.Double serverTime = displayClass.serverTime
		this.serverTime = serverTime
		return


