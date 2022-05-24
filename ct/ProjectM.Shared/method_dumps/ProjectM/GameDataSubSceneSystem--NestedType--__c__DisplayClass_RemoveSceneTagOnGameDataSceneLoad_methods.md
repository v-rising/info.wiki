Type: <>c__DisplayClass_RemoveSceneTagOnGameDataSceneLoad


	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSubSceneSystem/ProjectM.<>c__DisplayClass_RemoveSceneTagOnGameDataSceneLoad
	System.Void OriginalLambdaBody(Unity.Entities.Entity sceneEntity, Unity.Entities.DynamicBuffer`1<Unity.Scenes.ResolvedSectionEntity>& resolvedSectionEntities)
		ulong local3 = 0

		Unity.Entities.DynamicBuffer`1<Unity.Entities.Entity> dynamicBuffer = .Reinterpret<Unity.Entities.Entity>()

		Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()

		this.AddRange()
		ProjectM.GameDataSubSceneSystem <>4__this = this.<>4__this

		Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		System.Boolean boolean = .AddComponent<ProjectM.GameDataSubSceneSystem/HasRemovedSceneTags>(sceneEntity) //(Entity entity)

		System.String string = System.String.Format("Removing SceneTags from GameData Scene Entity {0}", boolean) //(String format, Object arg0)

		UnityEngine.Debug.Log(string) //(Object message)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSubSceneSystem/ProjectM.<>c__DisplayClass_RemoveSceneTagOnGameDataSceneLoad
	System.Void ReadFromDisplayClass(ProjectM.GameDataSubSceneSystem/<>c__DisplayClass11_0& displayClass)
		this.removeSceneTagFromSections = constant1
		ProjectM.GameDataSubSceneSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSubSceneSystem/ProjectM.<>c__DisplayClass_RemoveSceneTagOnGameDataSceneLoad
	System.Void WriteToDisplayClass(ProjectM.GameDataSubSceneSystem/<>c__DisplayClass11_0& displayClass)
		displayClass.removeSceneTagFromSections = constant1
		ProjectM.GameDataSubSceneSystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSubSceneSystem/ProjectM.<>c__DisplayClass_RemoveSceneTagOnGameDataSceneLoad
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.GameDataSubSceneSystem/ProjectM.<>c__DisplayClass_RemoveSceneTagOnGameDataSceneLoad._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSubSceneSystem/ProjectM.<>c__DisplayClass_RemoveSceneTagOnGameDataSceneLoad
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)

		ProjectM.GameDataSubSceneSystem/ProjectM.<>c__DisplayClass_RemoveSceneTagOnGameDataSceneLoad/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.GameDataSubSceneSystem/ProjectM.<>c__DisplayClass_RemoveSceneTagOnGameDataSceneLoad/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		ProjectM.GameDataSubSceneSystem/ProjectM.<>c__DisplayClass_RemoveSceneTagOnGameDataSceneLoad <>c__DisplayClass_RemoveSceneTagOnGameDataSceneLoad = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.GameDataSubSceneSystem/ProjectM.<>c__DisplayClass_RemoveSceneTagOnGameDataSceneLoad>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_RemoveSceneTagOnGameDataSceneLoad.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSubSceneSystem/ProjectM.<>c__DisplayClass_RemoveSceneTagOnGameDataSceneLoad
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 80 = 80
		ulong local4 = 0

		ProjectM.GameDataSubSceneSystem/ProjectM.<>c__DisplayClass_RemoveSceneTagOnGameDataSceneLoad/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_sceneEntity = runtimes.runtime_sceneEntity
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.GameDataSubSceneSystem/ProjectM.<>c__DisplayClass_RemoveSceneTagOnGameDataSceneLoad._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSubSceneSystem/ProjectM.<>c__DisplayClass_RemoveSceneTagOnGameDataSceneLoad
	System.Void ScheduleTimeInitialize(ProjectM.GameDataSubSceneSystem componentSystem, ProjectM.GameDataSubSceneSystem/<>c__DisplayClass11_0& displayClass)
		this.removeSceneTagFromSections = constant1
		ProjectM.GameDataSubSceneSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this


