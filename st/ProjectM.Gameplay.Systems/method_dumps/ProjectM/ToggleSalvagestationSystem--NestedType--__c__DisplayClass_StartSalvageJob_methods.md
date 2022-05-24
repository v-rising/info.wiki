Type: <>c__DisplayClass_StartSalvageJob


	Generated Pseudocode:

	Declaring Type: ProjectM.ToggleSalvagestationSystem/ProjectM.<>c__DisplayClass_StartSalvageJob
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.ToggleSalvageEvent& startSalvage, ProjectM.Network.FromCharacter& fromCharacter)

		System.Boolean boolean = this.TryGetValue()

		if (boolean != False)
		    ProjectM.ToggleSalvagestationSystem <>4__this = this.<>4__this
		    ulong local6 = 0

		    Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		    System.Boolean boolean2 = <>4__this.HasComponent<ProjectM.Salvagestation>(local6) //(Entity entity)

		    if (boolean2 != False)
		        ProjectM.ToggleSalvagestationSystem <>4__this2 = this.<>4__this
		        Unity.Entities.Entity character = fromCharacter.Character

		        Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager

		        System.Boolean isInteractingWithInventory = ProjectM.ClientEventValidation.IsInteractingWithInventory()

		        if (isInteractingWithInventory != False)
		            ProjectM.ToggleSalvagestationSystem <>4__this3 = this.<>4__this
		            ulong local16 = 0

		            Unity.Entities.EntityManager entityManager3 = <>4__this3.EntityManager

		            ProjectM.Salvagestation componentData = <>4__this3.GetComponentData<ProjectM.Salvagestation>(local16) //(Entity entity)
		            ProjectM.ToggleSalvagestationSystem <>4__this4 = this.<>4__this
		            System.Single progress = componentData.Progress
		            ProjectM.SequenceGUID activeSequenceGuid = componentData.ActiveSequenceGuid
		            ulong local23 = 0
		            System.Boolean local25 = componentData == 0

		            Unity.Entities.EntityManager entityManager4 = <>4__this4.EntityManager

		            <>4__this4.SetComponentData<ProjectM.Salvagestation>()
		        endif
                
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ToggleSalvagestationSystem/ProjectM.<>c__DisplayClass_StartSalvageJob
	System.Void ReadFromDisplayClass(ProjectM.ToggleSalvagestationSystem/<>c__DisplayClass3_0& displayClass)
		this.networkIdToEntityMap = constant1
		ProjectM.ToggleSalvagestationSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this



	Generated Pseudocode:

	Declaring Type: ProjectM.ToggleSalvagestationSystem/ProjectM.<>c__DisplayClass_StartSalvageJob
	System.Void WriteToDisplayClass(ProjectM.ToggleSalvagestationSystem/<>c__DisplayClass3_0& displayClass)
		displayClass.networkIdToEntityMap = constant1
		ProjectM.ToggleSalvagestationSystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this



	Generated Pseudocode:

	Declaring Type: ProjectM.ToggleSalvagestationSystem/ProjectM.<>c__DisplayClass_StartSalvageJob
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ToggleSalvagestationSystem/ProjectM.<>c__DisplayClass_StartSalvageJob._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.ToggleSalvagestationSystem/ProjectM.<>c__DisplayClass_StartSalvageJob
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.ToggleSalvagestationSystem/ProjectM.<>c__DisplayClass_StartSalvageJob/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ToggleSalvagestationSystem/ProjectM.<>c__DisplayClass_StartSalvageJob/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		ProjectM.Network.ToggleSalvageEvent toggleSalvageEvent = .For()

		T t = .For()

		ProjectM.ToggleSalvagestationSystem/ProjectM.<>c__DisplayClass_StartSalvageJob <>c__DisplayClass_StartSalvageJob = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ToggleSalvagestationSystem/ProjectM.<>c__DisplayClass_StartSalvageJob>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_StartSalvageJob.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ToggleSalvagestationSystem/ProjectM.<>c__DisplayClass_StartSalvageJob
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 104 = 104
		ulong local4 = 0

		ProjectM.ToggleSalvagestationSystem/ProjectM.<>c__DisplayClass_StartSalvageJob/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		System.Int32 _typeIndex = runtimes.runtime_startSalvage._typeIndex
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.ToggleSalvagestationSystem/ProjectM.<>c__DisplayClass_StartSalvageJob._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ToggleSalvagestationSystem/ProjectM.<>c__DisplayClass_StartSalvageJob
	System.Void ScheduleTimeInitialize(ProjectM.ToggleSalvagestationSystem componentSystem, ProjectM.ToggleSalvagestationSystem/<>c__DisplayClass3_0& displayClass)
		this.networkIdToEntityMap = constant1
		ProjectM.ToggleSalvagestationSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this


