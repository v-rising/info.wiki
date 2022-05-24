Type: <>c__DisplayClass_UpdatePreviews_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_UpdatePreviews_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Transforms.Translation& translation, Unity.Transforms.Rotation& rotation)

		.<UpdatePreviews>b__6_0(entity, translation, rotation) //(Entity entity, Translation& translation, Rotation& rotation)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_UpdatePreviews_LambdaJob0
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_UpdatePreviews_LambdaJob0._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_UpdatePreviews_LambdaJob0
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_UpdatePreviews_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_UpdatePreviews_LambdaJob0/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		T t = .For()
		  = .

		T t2 = .For()

		ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_UpdatePreviews_LambdaJob0 <>c__DisplayClass_UpdatePreviews_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_UpdatePreviews_LambdaJob0>(jobStructPtr) //(Void* ptr)

		.<UpdatePreviews>b__6_0()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_UpdatePreviews_LambdaJob0
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 104 = 104
		ulong local4 = 0

		ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_UpdatePreviews_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		System.Int32 _typeIndex = runtimes.runtime_translation._typeIndex
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_UpdatePreviews_LambdaJob0._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_UpdatePreviews_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Presentation.WallpaperSystem componentSystem)
		this.hostInstance = componentSystem


