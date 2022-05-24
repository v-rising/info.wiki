Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.InitializeAchievementDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.AchievementOwner& achievementOwner)
		ulong local3 = 0

		System.Boolean boolean = this.TryGetValue()

		if (boolean != False)
		    ProjectM.InitializeAchievementDataSystem <>4__this = this.<>4__this

		    Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		    Unity.Entities.Entity entity = .Instantiate()
		    ProjectM.InitializeAchievementDataSystem <>4__this2 = this.<>4__this

		    Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager

		    ProjectM.SpawnUtility.DisableSpawned(entityManager2, entity) //(EntityManager entityManager, Entity entity)

		    [instruction error - managed method being called is null]
		      = entityManager2.
		    achievementOwner.Entity._Entity.Version = entityManager2
		    ProjectM.InitializeAchievementDataSystem <>4__this3 = this.<>4__this

		    Unity.Entities.EntityManager entityManager3 = <>4__this3.EntityManager

		    ..ctor(entity) //(Entity parent)

		    System.Boolean boolean2 = .AddComponentData<ProjectM.Attach>()
		    ProjectM.InitializeAchievementDataSystem <>4__this4 = this.<>4__this

		    Unity.Entities.EntityManager entityManager4 = <>4__this4.EntityManager

		    System.Boolean boolean3 = EntityManagerExtensions.TryGetBuffer<ProjectM.Network.OnlySyncToUserBuffer>(entityManager4, entity, local3) //(EntityManager entityManager, Entity entity, DynamicBuffer`1& buffer)

		    if (boolean3 != False)

		        System.Int32 int32 = .Add(entity) //(T elem)
		    endif
            
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.InitializeAchievementDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.InitializeAchievementDataSystem/<>c__DisplayClass2_0& displayClass)
		this.prefabLookup = constant1
		ProjectM.InitializeAchievementDataSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this



	Generated Pseudocode:

	Declaring Type: ProjectM.InitializeAchievementDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.InitializeAchievementDataSystem/<>c__DisplayClass2_0& displayClass)
		displayClass.prefabLookup = constant1
		ProjectM.InitializeAchievementDataSystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this



	Generated Pseudocode:

	Declaring Type: ProjectM.InitializeAchievementDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.InitializeAchievementDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.InitializeAchievementDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.InitializeAchievementDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.InitializeAchievementDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		T t = .For()

		ProjectM.InitializeAchievementDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.InitializeAchievementDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_OnUpdate_LambdaJob0.OriginalLambdaBody()

		.WriteBack()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InitializeAchievementDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 88 = 88
		ulong local4 = 0

		ProjectM.InitializeAchievementDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.InitializeAchievementDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InitializeAchievementDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.InitializeAchievementDataSystem componentSystem, ProjectM.InitializeAchievementDataSystem/<>c__DisplayClass2_0& displayClass)
		this.prefabLookup = constant1
		ProjectM.InitializeAchievementDataSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this


