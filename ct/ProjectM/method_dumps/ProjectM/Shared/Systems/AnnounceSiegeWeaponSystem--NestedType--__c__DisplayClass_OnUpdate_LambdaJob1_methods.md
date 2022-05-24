Type: <>c__DisplayClass_OnUpdate_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.AnnounceSiegeWeaponSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void OriginalLambdaBody(ProjectM.Network.User& user)

		Unity.Entities.EntityManager entityManager = .EntityManager
		ulong local4 = 0

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.NewSiegeWeapon>(entityManager, local4, user) //(EntityManager entityManager, T eventData, User& toUser)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.AnnounceSiegeWeaponSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ReadFromDisplayClass(ProjectM.Shared.Systems.AnnounceSiegeWeaponSystem/<>c__DisplayClass4_0& displayClass)
		ProjectM.Shared.Systems.AnnounceSiegeWeaponSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.AnnounceSiegeWeaponSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void WriteToDisplayClass(ProjectM.Shared.Systems.AnnounceSiegeWeaponSystem/<>c__DisplayClass4_0& displayClass)
		displayClass.<>4__this = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.AnnounceSiegeWeaponSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Shared.Systems.AnnounceSiegeWeaponSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob1._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.AnnounceSiegeWeaponSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)

		ProjectM.Shared.Systems.AnnounceSiegeWeaponSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Shared.Systems.AnnounceSiegeWeaponSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		T t = .For()
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .

		ProjectM.Shared.Systems.AnnounceSiegeWeaponSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob1 <>c__DisplayClass_OnUpdate_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Shared.Systems.AnnounceSiegeWeaponSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob1>(jobStructPtr) //(Void* ptr)

		Unity.Entities.EntityManager entityManager = .EntityManager

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.NewSiegeWeapon>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.AnnounceSiegeWeaponSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 80 = 80
		ulong local4 = 0

		ProjectM.Shared.Systems.AnnounceSiegeWeaponSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/StructuralChangeRuntime<ProjectM.Network.User> runtime_user = runtimes.runtime_user
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.Shared.Systems.AnnounceSiegeWeaponSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob1._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.AnnounceSiegeWeaponSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.Shared.Systems.AnnounceSiegeWeaponSystem componentSystem, ProjectM.Shared.Systems.AnnounceSiegeWeaponSystem/<>c__DisplayClass4_0& displayClass)
		ProjectM.Shared.Systems.AnnounceSiegeWeaponSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this


