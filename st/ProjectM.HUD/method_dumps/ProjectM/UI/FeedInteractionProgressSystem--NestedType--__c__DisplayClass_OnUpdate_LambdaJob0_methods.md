Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.FeedInteractionProgressSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.UI.UICanvasBase& canvasBase)
		//UNKNOWN CLASS OFFSET READ HERE

		ProjectM.UI.FeedInteractionProgress feedInteractionProgress = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.FeedInteractionProgress>()

		Unity.Entities.EntityManager entityManager = .EntityManager

		Unity.Entities.Entity entity = .CreateEntity()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.FeedInteractionProgressSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.UI.FeedInteractionProgressSystem/<>c__DisplayClass6_0& displayClass)
		this.<>4__this = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.FeedInteractionProgressSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.UI.FeedInteractionProgressSystem/<>c__DisplayClass6_0& displayClass)
		displayClass.<>4__this = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.FeedInteractionProgressSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void .cctor()

		if (constant1 == 0)
		endif
        
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.FeedInteractionProgressSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.FeedInteractionProgressSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)

		ProjectM.UI.FeedInteractionProgressSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.FeedInteractionProgressSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		ProjectM.UI.UICanvasBase uICanvasBase = .For(entity) //(Entity entity)

		ProjectM.UI.FeedInteractionProgressSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.FeedInteractionProgressSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobStructPtr) //(Void* ptr)
		UnityEngine.RectTransform hUDParent = uICanvasBase.HUDParent
		ProjectM.UI.FeedInteractionProgress feedInteractionProgress = uICanvasBase.FeedInteractionProgress

		ProjectM.UI.FeedInteractionProgress feedInteractionProgress2 = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.FeedInteractionProgress>(feedInteractionProgress, hUDParent) //(T prefab, RectTransform anchor)
		feedInteractionProgress. = feedInteractionProgress2

		Unity.Entities.EntityManager entityManager = .EntityManager

		Unity.Entities.Entity entity = .CreateEntity()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.FeedInteractionProgressSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 80 = 80
		ulong local4 = 0

		ProjectM.UI.FeedInteractionProgressSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.UI.FeedInteractionProgressSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.FeedInteractionProgressSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.UI.FeedInteractionProgressSystem componentSystem, ProjectM.UI.FeedInteractionProgressSystem/<>c__DisplayClass6_0& displayClass)
		this.<>4__this = constant1


