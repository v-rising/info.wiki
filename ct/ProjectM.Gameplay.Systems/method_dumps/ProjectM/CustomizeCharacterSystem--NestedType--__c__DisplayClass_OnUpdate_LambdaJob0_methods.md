Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.CustomizeCharacterSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.Network.CustomizeCharacterEvent& customizeEvent, ProjectM.Network.FromCharacter& fromCharacter)

		Unity.Entities.EntityManager entityManager = .EntityManager

		System.Boolean boolean = .HasComponent<ProjectM.Network.User>()

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager2 = .EntityManager

		    ProjectM.Network.User componentData = .GetComponentData<ProjectM.Network.User>()
		    System.UInt64 platformId = componentData.PlatformId

		    Unity.Entities.EntityManager entityManager3 = .EntityManager
		    Unity.Entities.Entity character = fromCharacter.Character

		    ProjectM.CustomizationFeatures componentData2 = .GetComponentData<ProjectM.CustomizationFeatures>(character) //(Entity entity)

		    Unity.Entities.EntityManager entityManager4 = .EntityManager

		    System.Boolean boolean2 = .ContainsValidData()

		    if (boolean2 != False)

		        Unity.Entities.EntityManager entityManager5 = .EntityManager

		        .SetComponentData<ProjectM.CustomizationFeatures>()
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CustomizeCharacterSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.CustomizeCharacterSystem/<>c__DisplayClass3_0& displayClass)
		this.<>4__this = constant1
		Unity.Entities.Entity settingsEntity = displayClass.settingsEntity
		this.settingsEntity = settingsEntity
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CustomizeCharacterSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.CustomizeCharacterSystem/<>c__DisplayClass3_0& displayClass)
		displayClass.<>4__this = constant1
		Unity.Entities.Entity settingsEntity = this.settingsEntity
		displayClass.settingsEntity = settingsEntity
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CustomizeCharacterSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.CustomizeCharacterSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.CustomizeCharacterSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.CustomizeCharacterSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.CustomizeCharacterSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		ProjectM.Network.CustomizeCharacterEvent customizeCharacterEvent = .For()

		T t = .For()

		ProjectM.CustomizeCharacterSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.CustomizeCharacterSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_OnUpdate_LambdaJob0.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CustomizeCharacterSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 96 = 96
		ulong local4 = 0

		ProjectM.CustomizeCharacterSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/StructuralChangeRuntime<ProjectM.Network.CustomizeCharacterEvent> runtime_customizeEvent = runtimes.runtime_customizeEvent
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/StructuralChangeRuntime<ProjectM.Network.FromCharacter> runtime_fromCharacter = runtimes.runtime_fromCharacter
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.CustomizeCharacterSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CustomizeCharacterSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.CustomizeCharacterSystem componentSystem, ProjectM.CustomizeCharacterSystem/<>c__DisplayClass3_0& displayClass)
		this.<>4__this = constant1
		Unity.Entities.Entity settingsEntity = displayClass.settingsEntity
		this.settingsEntity = settingsEntity
		return


