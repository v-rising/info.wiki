Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DangerTextParentSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.UI.UICanvasBase& canvasBase)
		//UNKNOWN CLASS OFFSET READ HERE

		ProjectM.UI.DangerTextParent dangerTextParent = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.DangerTextParent>()

		Unity.Entities.EntityManager entityManager = .EntityManager

		Unity.Entities.Entity entity = .CreateEntity()
		//UNKNOWN CLASS OFFSET READ HERE

		Unity.Entities.EntityManager entityManager2 = .EntityManager
		ProjectM.PrefabCollectionSystem prefabCollectionSystem = this.prefabCollectionSystem

		canvasBase.Initialize(entityManager2, prefabCollectionSystem, entity) //(EntityManager entityManager, PrefabCollectionSystem prefabCollectionSystem, Entity hybridEntity)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DangerTextParentSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.UI.DangerTextParentSystem/<>c__DisplayClass3_0& displayClass)
		this.<>4__this = constant1
		ProjectM.PrefabCollectionSystem prefabCollectionSystem = displayClass.prefabCollectionSystem
		this.prefabCollectionSystem = prefabCollectionSystem



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DangerTextParentSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.UI.DangerTextParentSystem/<>c__DisplayClass3_0& displayClass)
		displayClass.<>4__this = constant1
		ProjectM.PrefabCollectionSystem prefabCollectionSystem = this.prefabCollectionSystem
		displayClass.prefabCollectionSystem = prefabCollectionSystem



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DangerTextParentSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.DangerTextParentSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DangerTextParentSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)

		ProjectM.UI.DangerTextParentSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.DangerTextParentSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		ProjectM.UI.UICanvasBase uICanvasBase = .For(entity) //(Entity entity)

		ProjectM.UI.DangerTextParentSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.DangerTextParentSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_OnUpdate_LambdaJob0.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DangerTextParentSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 80 = 80
		ulong local4 = 0

		ProjectM.UI.DangerTextParentSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.UI.DangerTextParentSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DangerTextParentSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.UI.DangerTextParentSystem componentSystem, ProjectM.UI.DangerTextParentSystem/<>c__DisplayClass3_0& displayClass)
		this.<>4__this = constant1
		ProjectM.PrefabCollectionSystem prefabCollectionSystem = displayClass.prefabCollectionSystem
		this.prefabCollectionSystem = prefabCollectionSystem


