Type: <>c__DisplayClass_CloseBuildMenuImpairedSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.BuildMenuImpairSystem/ProjectM.<>c__DisplayClass_CloseBuildMenuImpairedSystem
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Buff& buff)

		[instruction error - managed method being called is null]

		if (buff != 0)
		    Unity.Entities.World clientWorld = this.clientWorld

		    ProjectM.UI.HUDMenuType currentMenu = ProjectM.UI.HUDMenuManager.GetCurrentMenu(clientWorld) //(World clientWorld)

		    if (currentMenu == 1)
		        Unity.Entities.World clientWorld2 = this.clientWorld

		        ProjectM.UI.HUDMenuManager.CloseMenu(clientWorld2) //(World clientWorld)
		        return
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.BuildMenuImpairSystem/ProjectM.<>c__DisplayClass_CloseBuildMenuImpairedSystem
	System.Void ReadFromDisplayClass(ProjectM.BuildMenuImpairSystem/<>c__DisplayClass0_0& displayClass)
		this.localPlayer = constant1
		Unity.Entities.World clientWorld = displayClass.clientWorld
		this.clientWorld = clientWorld



	Generated Pseudocode:

	Declaring Type: ProjectM.BuildMenuImpairSystem/ProjectM.<>c__DisplayClass_CloseBuildMenuImpairedSystem
	System.Void WriteToDisplayClass(ProjectM.BuildMenuImpairSystem/<>c__DisplayClass0_0& displayClass)
		displayClass.localPlayer = constant1
		Unity.Entities.World clientWorld = this.clientWorld
		displayClass.clientWorld = clientWorld



	Generated Pseudocode:

	Declaring Type: ProjectM.BuildMenuImpairSystem/ProjectM.<>c__DisplayClass_CloseBuildMenuImpairedSystem
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.BuildMenuImpairSystem/ProjectM.<>c__DisplayClass_CloseBuildMenuImpairedSystem._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.BuildMenuImpairSystem/ProjectM.<>c__DisplayClass_CloseBuildMenuImpairedSystem
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.BuildMenuImpairSystem/ProjectM.<>c__DisplayClass_CloseBuildMenuImpairedSystem/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.BuildMenuImpairSystem/ProjectM.<>c__DisplayClass_CloseBuildMenuImpairedSystem/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		T t = .For()

		ProjectM.BuildMenuImpairSystem/ProjectM.<>c__DisplayClass_CloseBuildMenuImpairedSystem <>c__DisplayClass_CloseBuildMenuImpairedSystem = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.BuildMenuImpairSystem/ProjectM.<>c__DisplayClass_CloseBuildMenuImpairedSystem>(jobStructPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		if (<>c__DisplayClass_CloseBuildMenuImpairedSystem != 0)
		    Unity.Entities.World clientWorld = <>c__DisplayClass_CloseBuildMenuImpairedSystem.clientWorld

		    ProjectM.UI.HUDMenuType currentMenu = ProjectM.UI.HUDMenuManager.GetCurrentMenu(clientWorld) //(World clientWorld)

		    if (currentMenu == 1)
		        Unity.Entities.World clientWorld2 = <>c__DisplayClass_CloseBuildMenuImpairedSystem.clientWorld

		        ProjectM.UI.HUDMenuManager.CloseMenu(clientWorld2) //(World clientWorld)
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.BuildMenuImpairSystem/ProjectM.<>c__DisplayClass_CloseBuildMenuImpairedSystem
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 88 = 88
		ulong local4 = 0

		ProjectM.BuildMenuImpairSystem/ProjectM.<>c__DisplayClass_CloseBuildMenuImpairedSystem/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.BuildMenuImpairSystem/ProjectM.<>c__DisplayClass_CloseBuildMenuImpairedSystem._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BuildMenuImpairSystem/ProjectM.<>c__DisplayClass_CloseBuildMenuImpairedSystem
	System.Void ScheduleTimeInitialize(ProjectM.BuildMenuImpairSystem componentSystem, ProjectM.BuildMenuImpairSystem/<>c__DisplayClass0_0& displayClass)
		this.localPlayer = constant1
		Unity.Entities.World clientWorld = displayClass.clientWorld
		this.clientWorld = clientWorld


