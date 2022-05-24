Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnalyzeBloodFountainPlacementSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.PreviewPlacementBuff& previewBuff)
		ulong local3 = 0
		ProjectM.PrefabGUID blueprintPrefabGuid = previewBuff.BlueprintPrefabGuid

		[instruction error - managed method being called is null]

		if (local3 == 0)
		    ProjectM.UI.AnalyzeBloodFountainPlacementSystem <>4__this = this.<>4__this

		    Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.UI.AnalyzeBloodFountainPlacement_BlockBuffer> dynamicBuffer = .AddBuffer<ProjectM.UI.AnalyzeBloodFountainPlacement_BlockBuffer>()
		    ulong local11 = 0
		    System.Single single = previewBuff.MouseWorldPosition.z

		    ProjectM.UI.AnalyzeBloodFountainPlacementSystem.UpdateOperation()
		    ProjectM.UI.AnalyzeBloodFountainPlacementSystem <>4__this2 = this.<>4__this

		    Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager

		    System.Boolean boolean = .AddComponentData<ProjectM.UI.AnalyzeBloodFountainPlacement>(entity, local11) //(Entity entity, T componentData)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnalyzeBloodFountainPlacementSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.UI.AnalyzeBloodFountainPlacementSystem/<>c__DisplayClass9_0& displayClass)
		this.bloodFountainBlueprint = constant1
		ProjectM.UI.AnalyzeBloodFountainPlacementSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnalyzeBloodFountainPlacementSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.UI.AnalyzeBloodFountainPlacementSystem/<>c__DisplayClass9_0& displayClass)
		displayClass.bloodFountainBlueprint = constant1
		ProjectM.UI.AnalyzeBloodFountainPlacementSystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnalyzeBloodFountainPlacementSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.AnalyzeBloodFountainPlacementSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnalyzeBloodFountainPlacementSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		System.Int32 112 = 112

		ProjectM.UI.AnalyzeBloodFountainPlacementSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.AnalyzeBloodFountainPlacementSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		T t = .For()
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .

		ProjectM.UI.AnalyzeBloodFountainPlacementSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.AnalyzeBloodFountainPlacementSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_OnUpdate_LambdaJob0.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnalyzeBloodFountainPlacementSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 88 = 88
		ulong local4 = 0

		ProjectM.UI.AnalyzeBloodFountainPlacementSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.UI.AnalyzeBloodFountainPlacementSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnalyzeBloodFountainPlacementSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.UI.AnalyzeBloodFountainPlacementSystem componentSystem, ProjectM.UI.AnalyzeBloodFountainPlacementSystem/<>c__DisplayClass9_0& displayClass)
		this.bloodFountainBlueprint = constant1
		ProjectM.UI.AnalyzeBloodFountainPlacementSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this


