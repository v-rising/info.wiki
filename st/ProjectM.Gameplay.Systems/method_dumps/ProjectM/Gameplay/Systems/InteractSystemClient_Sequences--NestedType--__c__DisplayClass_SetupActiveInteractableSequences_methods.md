Type: <>c__DisplayClass_SetupActiveInteractableSequences


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractSystemClient_Sequences/ProjectM.Gameplay.Systems.<>c__DisplayClass_SetupActiveInteractableSequences
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.InteractableSequence& interactable)

		System.Boolean isEmpty = .IsEmpty

		if (isEmpty != False)

		    [instruction error - managed method being called is null]

		    System.Boolean boolean = this.TryGetValue()

		    if (boolean != False)
		        ProjectM.Gameplay.Systems.InteractSystemClient_Sequences <>4__this = this.<>4__this

		        Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		        ProjectM.SequenceState sequenceState = ProjectM.SequenceUtility.PlaySequence()
		        interactable.ActiveInteractionSequence = sequenceState
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractSystemClient_Sequences/ProjectM.Gameplay.Systems.<>c__DisplayClass_SetupActiveInteractableSequences
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.InteractSystemClient_Sequences/<>c__DisplayClass5_0& displayClass)
		this.prefabMap = constant1
		ProjectM.Gameplay.Systems.InteractSystemClient_Sequences <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractSystemClient_Sequences/ProjectM.Gameplay.Systems.<>c__DisplayClass_SetupActiveInteractableSequences
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.InteractSystemClient_Sequences/<>c__DisplayClass5_0& displayClass)
		displayClass.prefabMap = constant1
		ProjectM.Gameplay.Systems.InteractSystemClient_Sequences <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractSystemClient_Sequences/ProjectM.Gameplay.Systems.<>c__DisplayClass_SetupActiveInteractableSequences
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Gameplay.Systems.InteractSystemClient_Sequences/ProjectM.Gameplay.Systems.<>c__DisplayClass_SetupActiveInteractableSequences._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractSystemClient_Sequences/ProjectM.Gameplay.Systems.<>c__DisplayClass_SetupActiveInteractableSequences
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.Gameplay.Systems.InteractSystemClient_Sequences/ProjectM.Gameplay.Systems.<>c__DisplayClass_SetupActiveInteractableSequences/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.InteractSystemClient_Sequences/ProjectM.Gameplay.Systems.<>c__DisplayClass_SetupActiveInteractableSequences/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		T t = .For()
		  = .

		ProjectM.Gameplay.Systems.InteractSystemClient_Sequences/ProjectM.Gameplay.Systems.<>c__DisplayClass_SetupActiveInteractableSequences <>c__DisplayClass_SetupActiveInteractableSequences = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.InteractSystemClient_Sequences/ProjectM.Gameplay.Systems.<>c__DisplayClass_SetupActiveInteractableSequences>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_SetupActiveInteractableSequences.OriginalLambdaBody()

		.WriteBack(entity, local3, local3) //(Entity entity, T& lambdaComponent, T& originalComponent)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractSystemClient_Sequences/ProjectM.Gameplay.Systems.<>c__DisplayClass_SetupActiveInteractableSequences
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 88 = 88
		ulong local4 = 0

		ProjectM.Gameplay.Systems.InteractSystemClient_Sequences/ProjectM.Gameplay.Systems.<>c__DisplayClass_SetupActiveInteractableSequences/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.Gameplay.Systems.InteractSystemClient_Sequences/ProjectM.Gameplay.Systems.<>c__DisplayClass_SetupActiveInteractableSequences._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractSystemClient_Sequences/ProjectM.Gameplay.Systems.<>c__DisplayClass_SetupActiveInteractableSequences
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.InteractSystemClient_Sequences componentSystem, ProjectM.Gameplay.Systems.InteractSystemClient_Sequences/<>c__DisplayClass5_0& displayClass)
		this.prefabMap = constant1
		ProjectM.Gameplay.Systems.InteractSystemClient_Sequences <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this


