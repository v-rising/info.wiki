Type: <>c__DisplayClass_StartRefiningJob


	Generated Pseudocode:

	Declaring Type: ProjectM.ToggleRefiningSystem/ProjectM.<>c__DisplayClass_StartRefiningJob
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.ToggleRefiningEvent& startRefining, ProjectM.Network.FromCharacter& fromCharacter)

		System.Boolean boolean = this.TryGetValue()

		if (boolean != False)
		    ProjectM.ToggleRefiningSystem <>4__this = this.<>4__this
		    Unity.Entities.Entity character = fromCharacter.Character

		    Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		    System.Boolean isInteractingWithInventory = ProjectM.ClientEventValidation.IsInteractingWithInventory()

		    if (isInteractingWithInventory != False)
		        ProjectM.ToggleRefiningSystem <>4__this2 = this.<>4__this
		        ulong local12 = 0

		        Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager

		        System.Boolean boolean2 = <>4__this2.HasComponent<ProjectM.BurnContainer>(local12) //(Entity entity)

		        if (boolean2 != False)
		            ProjectM.ToggleRefiningSystem <>4__this3 = this.<>4__this
		            ulong local16 = 0

		            Unity.Entities.EntityManager entityManager3 = <>4__this3.EntityManager

		            ProjectM.BurnContainer componentData = <>4__this3.GetComponentData<ProjectM.BurnContainer>(local16) //(Entity entity)
		            ProjectM.ToggleRefiningSystem <>4__this4 = this.<>4__this
		            System.Boolean local20 = componentData == 0
		            ulong local21 = 0

		            Unity.Entities.EntityManager entityManager4 = <>4__this4.EntityManager

		            <>4__this4.SetComponentData<ProjectM.BurnContainer>(local21, componentData) //(Entity entity, T componentData)
		        endif
                
		        ProjectM.ToggleRefiningSystem <>4__this5 = this.<>4__this
		        ulong local24 = 0

		        Unity.Entities.EntityManager entityManager5 = <>4__this5.EntityManager

		        System.Boolean boolean3 = <>4__this5.HasComponent<ProjectM.Refinementstation>(local24) //(Entity entity)

		        if (boolean3 == False)
                    goto INSN_181C5385E
                endif
		        ProjectM.ToggleRefiningSystem <>4__this6 = this.<>4__this
		        ulong local28 = 0

		        Unity.Entities.EntityManager entityManager6 = <>4__this6.EntityManager

		        ProjectM.Refinementstation componentData2 = <>4__this6.GetComponentData<ProjectM.Refinementstation>(local28) //(Entity entity)
		        ProjectM.ToggleRefiningSystem <>4__this7 = this.<>4__this
		        System.Single progress = componentData2.Progress
		        ProjectM.SequenceGUID activeSequenceGuid = componentData2.ActiveSequenceGuid
		        ulong local35 = 0
		        System.Boolean local37 = componentData2 == 0

		        Unity.Entities.EntityManager entityManager7 = <>4__this7.EntityManager

		        <>4__this7.SetComponentData<ProjectM.Refinementstation>()
		    endif
            
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ToggleRefiningSystem/ProjectM.<>c__DisplayClass_StartRefiningJob
	System.Void ReadFromDisplayClass(ProjectM.ToggleRefiningSystem/<>c__DisplayClass3_0& displayClass)
		this.networkIdToEntityMap = constant1
		ProjectM.ToggleRefiningSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this



	Generated Pseudocode:

	Declaring Type: ProjectM.ToggleRefiningSystem/ProjectM.<>c__DisplayClass_StartRefiningJob
	System.Void WriteToDisplayClass(ProjectM.ToggleRefiningSystem/<>c__DisplayClass3_0& displayClass)
		displayClass.networkIdToEntityMap = constant1
		ProjectM.ToggleRefiningSystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this



	Generated Pseudocode:

	Declaring Type: ProjectM.ToggleRefiningSystem/ProjectM.<>c__DisplayClass_StartRefiningJob
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ToggleRefiningSystem/ProjectM.<>c__DisplayClass_StartRefiningJob._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.ToggleRefiningSystem/ProjectM.<>c__DisplayClass_StartRefiningJob
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.ToggleRefiningSystem/ProjectM.<>c__DisplayClass_StartRefiningJob/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ToggleRefiningSystem/ProjectM.<>c__DisplayClass_StartRefiningJob/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		ProjectM.Network.ToggleRefiningEvent toggleRefiningEvent = .For()

		T t = .For()

		ProjectM.ToggleRefiningSystem/ProjectM.<>c__DisplayClass_StartRefiningJob <>c__DisplayClass_StartRefiningJob = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ToggleRefiningSystem/ProjectM.<>c__DisplayClass_StartRefiningJob>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_StartRefiningJob.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ToggleRefiningSystem/ProjectM.<>c__DisplayClass_StartRefiningJob
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 104 = 104
		ulong local4 = 0

		ProjectM.ToggleRefiningSystem/ProjectM.<>c__DisplayClass_StartRefiningJob/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		System.Int32 _typeIndex = runtimes.runtime_startRefining._typeIndex
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.ToggleRefiningSystem/ProjectM.<>c__DisplayClass_StartRefiningJob._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ToggleRefiningSystem/ProjectM.<>c__DisplayClass_StartRefiningJob
	System.Void ScheduleTimeInitialize(ProjectM.ToggleRefiningSystem componentSystem, ProjectM.ToggleRefiningSystem/<>c__DisplayClass3_0& displayClass)
		this.networkIdToEntityMap = constant1
		ProjectM.ToggleRefiningSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this


