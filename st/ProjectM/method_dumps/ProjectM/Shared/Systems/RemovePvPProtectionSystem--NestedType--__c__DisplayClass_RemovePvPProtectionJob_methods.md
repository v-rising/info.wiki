Type: <>c__DisplayClass_RemovePvPProtectionJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.RemovePvPProtectionSystem/ProjectM.Shared.Systems.<>c__DisplayClass_RemovePvPProtectionJob
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.RemovePvPProtectionEvent& startCraftEvent, ProjectM.Network.FromCharacter& fromCharacter)

		Unity.Entities.EntityManager entityManager = .EntityManager
		ProjectM.ServerBootstrapSystem serverBootstrapSystem = this.serverBootstrapSystem
		ProjectM.ServerHostData _ServerHostData = serverBootstrapSystem._ServerHostData

		System.Boolean boolean = ProjectM.BuffUtility.TryGetBuff()

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager2 = .EntityManager

		    ProjectM.Shared.DestroyUtility.Destroy()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.RemovePvPProtectionSystem/ProjectM.Shared.Systems.<>c__DisplayClass_RemovePvPProtectionJob
	System.Void ReadFromDisplayClass(ProjectM.Shared.Systems.RemovePvPProtectionSystem/<>c__DisplayClass1_0& displayClass)
		this.<>4__this = constant1
		ProjectM.ServerBootstrapSystem serverBootstrapSystem = displayClass.serverBootstrapSystem
		this.serverBootstrapSystem = serverBootstrapSystem



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.RemovePvPProtectionSystem/ProjectM.Shared.Systems.<>c__DisplayClass_RemovePvPProtectionJob
	System.Void WriteToDisplayClass(ProjectM.Shared.Systems.RemovePvPProtectionSystem/<>c__DisplayClass1_0& displayClass)
		displayClass.<>4__this = constant1
		ProjectM.ServerBootstrapSystem serverBootstrapSystem = this.serverBootstrapSystem
		displayClass.serverBootstrapSystem = serverBootstrapSystem



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.RemovePvPProtectionSystem/ProjectM.Shared.Systems.<>c__DisplayClass_RemovePvPProtectionJob
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Shared.Systems.RemovePvPProtectionSystem/ProjectM.Shared.Systems.<>c__DisplayClass_RemovePvPProtectionJob._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.RemovePvPProtectionSystem/ProjectM.Shared.Systems.<>c__DisplayClass_RemovePvPProtectionJob
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.Shared.Systems.RemovePvPProtectionSystem/ProjectM.Shared.Systems.<>c__DisplayClass_RemovePvPProtectionJob/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Shared.Systems.RemovePvPProtectionSystem/ProjectM.Shared.Systems.<>c__DisplayClass_RemovePvPProtectionJob/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		ProjectM.Network.RemovePvPProtectionEvent removePvPProtectionEvent = .For()

		T t = .For()

		ProjectM.Shared.Systems.RemovePvPProtectionSystem/ProjectM.Shared.Systems.<>c__DisplayClass_RemovePvPProtectionJob <>c__DisplayClass_RemovePvPProtectionJob = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Shared.Systems.RemovePvPProtectionSystem/ProjectM.Shared.Systems.<>c__DisplayClass_RemovePvPProtectionJob>(jobStructPtr) //(Void* ptr)
		ulong local12 = 0

		Unity.Entities.EntityManager entityManager = .EntityManager
		ProjectM.ServerBootstrapSystem serverBootstrapSystem = <>c__DisplayClass_RemovePvPProtectionJob.serverBootstrapSystem
		ProjectM.ServerHostData _ServerHostData = serverBootstrapSystem._ServerHostData

		System.Boolean boolean = ProjectM.BuffUtility.TryGetBuff()

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager2 = .EntityManager
		    ulong local22 = 0

		    ProjectM.Shared.DestroyUtility.Destroy(entityManager2, local12, local22) //(EntityManager entityManager, Entity entity, DestroyDebugReason debugReason)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.RemovePvPProtectionSystem/ProjectM.Shared.Systems.<>c__DisplayClass_RemovePvPProtectionJob
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 88 = 88
		ulong local4 = 0

		ProjectM.Shared.Systems.RemovePvPProtectionSystem/ProjectM.Shared.Systems.<>c__DisplayClass_RemovePvPProtectionJob/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.Shared.Systems.RemovePvPProtectionSystem/ProjectM.Shared.Systems.<>c__DisplayClass_RemovePvPProtectionJob._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.RemovePvPProtectionSystem/ProjectM.Shared.Systems.<>c__DisplayClass_RemovePvPProtectionJob
	System.Void ScheduleTimeInitialize(ProjectM.Shared.Systems.RemovePvPProtectionSystem componentSystem, ProjectM.Shared.Systems.RemovePvPProtectionSystem/<>c__DisplayClass1_0& displayClass)
		this.<>4__this = constant1
		ProjectM.ServerBootstrapSystem serverBootstrapSystem = displayClass.serverBootstrapSystem
		this.serverBootstrapSystem = serverBootstrapSystem


