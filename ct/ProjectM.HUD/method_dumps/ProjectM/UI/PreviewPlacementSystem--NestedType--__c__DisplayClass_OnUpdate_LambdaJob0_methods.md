Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PreviewPlacementSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.PreviewPlacementBuff& previewPlacementBuff)

		Unity.Entities.EntityManager entityManager = .EntityManager
		Unity.Entities.Entity editedEntity = this.editedEntity
		Unity.Entities.Entity localCharacter = this.localCharacter

		.DrawDebugShapes(entityManager, entity, localCharacter, editedEntity) //(EntityManager entityManager, Entity previewBuffEntity, Entity localPlayer, Entity editingEntity)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PreviewPlacementSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.UI.PreviewPlacementSystem/<>c__DisplayClass0_0& displayClass)
		this.<>4__this = constant1
		Unity.Entities.Entity localCharacter = displayClass.localCharacter
		this.localCharacter = localCharacter
		Unity.Entities.Entity editedEntity = displayClass.editedEntity
		this.editedEntity = editedEntity
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PreviewPlacementSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.UI.PreviewPlacementSystem/<>c__DisplayClass0_0& displayClass)
		displayClass.<>4__this = constant1
		Unity.Entities.Entity localCharacter = this.localCharacter
		displayClass.localCharacter = localCharacter
		Unity.Entities.Entity editedEntity = this.editedEntity
		displayClass.editedEntity = editedEntity
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PreviewPlacementSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.PreviewPlacementSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PreviewPlacementSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		System.Int32 112 = 112

		ProjectM.UI.PreviewPlacementSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.PreviewPlacementSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		T t = .For()
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .

		ProjectM.UI.PreviewPlacementSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.PreviewPlacementSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobStructPtr) //(Void* ptr)

		Unity.Entities.EntityManager entityManager = .EntityManager
		Unity.Entities.Entity editedEntity = <>c__DisplayClass_OnUpdate_LambdaJob0.editedEntity

		.DrawDebugShapes()

		.WriteBack()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PreviewPlacementSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 88 = 88
		ulong local4 = 0

		ProjectM.UI.PreviewPlacementSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.UI.PreviewPlacementSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PreviewPlacementSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.UI.PreviewPlacementSystem componentSystem, ProjectM.UI.PreviewPlacementSystem/<>c__DisplayClass0_0& displayClass)
		this.<>4__this = constant1
		Unity.Entities.Entity localCharacter = displayClass.localCharacter
		this.localCharacter = localCharacter
		Unity.Entities.Entity editedEntity = displayClass.editedEntity
		this.editedEntity = editedEntity
		return


