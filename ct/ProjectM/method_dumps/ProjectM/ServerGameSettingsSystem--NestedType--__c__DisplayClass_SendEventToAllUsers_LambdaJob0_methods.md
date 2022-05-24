Type: <>c__DisplayClass_SendEventToAllUsers_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.ServerGameSettingsSystem/ProjectM.<>c__DisplayClass_SendEventToAllUsers_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.Network.User& user)

		Unity.Entities.EntityManager entityManager = .EntityManager

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.PvPToggleEvent>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerGameSettingsSystem/ProjectM.<>c__DisplayClass_SendEventToAllUsers_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.ServerGameSettingsSystem/<>c__DisplayClass8_0& displayClass)
		this.<>4__this = constant1
		ProjectM.Network.PvPToggleEvent/ToggleType type = displayClass.type
		this.type = type
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerGameSettingsSystem/ProjectM.<>c__DisplayClass_SendEventToAllUsers_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.ServerGameSettingsSystem/<>c__DisplayClass8_0& displayClass)
		displayClass.<>4__this = constant1
		ProjectM.Network.PvPToggleEvent/ToggleType type = this.type
		displayClass.type = type
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerGameSettingsSystem/ProjectM.<>c__DisplayClass_SendEventToAllUsers_LambdaJob0
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ServerGameSettingsSystem/ProjectM.<>c__DisplayClass_SendEventToAllUsers_LambdaJob0._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerGameSettingsSystem/ProjectM.<>c__DisplayClass_SendEventToAllUsers_LambdaJob0
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)

		ProjectM.ServerGameSettingsSystem/ProjectM.<>c__DisplayClass_SendEventToAllUsers_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ServerGameSettingsSystem/ProjectM.<>c__DisplayClass_SendEventToAllUsers_LambdaJob0/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		T t = .For()
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .

		ProjectM.ServerGameSettingsSystem/ProjectM.<>c__DisplayClass_SendEventToAllUsers_LambdaJob0 <>c__DisplayClass_SendEventToAllUsers_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ServerGameSettingsSystem/ProjectM.<>c__DisplayClass_SendEventToAllUsers_LambdaJob0>(jobStructPtr) //(Void* ptr)

		Unity.Entities.EntityManager entityManager = .EntityManager

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.PvPToggleEvent>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerGameSettingsSystem/ProjectM.<>c__DisplayClass_SendEventToAllUsers_LambdaJob0
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 80 = 80
		ulong local4 = 0

		ProjectM.ServerGameSettingsSystem/ProjectM.<>c__DisplayClass_SendEventToAllUsers_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/StructuralChangeRuntime<ProjectM.Network.User> runtime_user = runtimes.runtime_user
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.ServerGameSettingsSystem/ProjectM.<>c__DisplayClass_SendEventToAllUsers_LambdaJob0._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerGameSettingsSystem/ProjectM.<>c__DisplayClass_SendEventToAllUsers_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.ServerGameSettingsSystem componentSystem, ProjectM.ServerGameSettingsSystem/<>c__DisplayClass8_0& displayClass)
		this.<>4__this = constant1
		ProjectM.Network.PvPToggleEvent/ToggleType type = displayClass.type
		this.type = type
		return


