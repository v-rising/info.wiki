Type: <>c__DisplayClass_RemoveActiveInteractableSequences


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractSystemClient_Sequences/ProjectM.Gameplay.Systems.<>c__DisplayClass_RemoveActiveInteractableSequences
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.InteractableSequence& interactable)

		System.Boolean isEmpty = .IsEmpty

		if (isEmpty == False)

		    Unity.Entities.EntityManager entityManager = .EntityManager

		    System.Boolean boolean = .HasComponent<Stunlock.Sequencer.SequenceInstance>()

		    if (boolean != False)

		        ProjectM.Shared.DestroyUtility.Destroy()
		    endif
            
		    ulong local14 = 0
		    interactable.ActiveInteractionSequence = local14

		    Unity.Entities.EntityManager entityManager2 = .EntityManager

		    System.Boolean boolean2 = .HasComponent<ProjectM.EndInteractableSequence>(entity) //(Entity entity)

		    if (boolean2 == False)
                goto INSN_180663260
            endif
		    ulong local18 = 0

		    Unity.Entities.EntityManager entityManager3 = .EntityManager

		    ProjectM.EndInteractableSequence componentData = .GetComponentData<ProjectM.EndInteractableSequence>(local18) //(Entity entity)
		      = componentData.

		    [instruction error - managed method being called is null]
		    ProjectM.SequenceGUID local22 = componentData.InteractionEndSequenceGuid

		    System.Boolean boolean3 = .TryGetValue()

		    if (boolean3 == False)
                goto INSN_180663260
            endif

		    Unity.Entities.EntityManager entityManager4 = .EntityManager
		    ulong local26 = 0

		    ProjectM.SequenceState sequenceState = ProjectM.SequenceUtility.PlaySequence(entityManager4, entity, entity, local26) //(EntityManager entityManager, Entity targetEntity, Entity sequencePrefab, Entity secondaryTargetEntity)

		    Unity.Entities.EntityManager entityManager5 = .EntityManager

		    .SetComponentData<ProjectM.EndInteractableSequence>()
		endif
        

		.RemoveComponent<ProjectM.InteractableWasActive>(entity) //(Entity e)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractSystemClient_Sequences/ProjectM.Gameplay.Systems.<>c__DisplayClass_RemoveActiveInteractableSequences
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.InteractSystemClient_Sequences/<>c__DisplayClass5_0& displayClass)
		ProjectM.Gameplay.Systems.InteractSystemClient_Sequences <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		EntityCommandBufferSafe destroyCommandBuffer = displayClass.destroyCommandBuffer
		this.destroyCommandBuffer = destroyCommandBuffer
		this.prefabMap = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractSystemClient_Sequences/ProjectM.Gameplay.Systems.<>c__DisplayClass_RemoveActiveInteractableSequences
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.InteractSystemClient_Sequences/<>c__DisplayClass5_0& displayClass)
		displayClass.<>4__this = constant1
		EntityCommandBufferSafe destroyCommandBuffer = this.destroyCommandBuffer
		displayClass.destroyCommandBuffer = destroyCommandBuffer
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabMap = this.prefabMap
		displayClass.prefabMap = prefabMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractSystemClient_Sequences/ProjectM.Gameplay.Systems.<>c__DisplayClass_RemoveActiveInteractableSequences
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Gameplay.Systems.InteractSystemClient_Sequences/ProjectM.Gameplay.Systems.<>c__DisplayClass_RemoveActiveInteractableSequences._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractSystemClient_Sequences/ProjectM.Gameplay.Systems.<>c__DisplayClass_RemoveActiveInteractableSequences
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.Gameplay.Systems.InteractSystemClient_Sequences/ProjectM.Gameplay.Systems.<>c__DisplayClass_RemoveActiveInteractableSequences/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.InteractSystemClient_Sequences/ProjectM.Gameplay.Systems.<>c__DisplayClass_RemoveActiveInteractableSequences/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		T t = .For()
		  = .

		ProjectM.Gameplay.Systems.InteractSystemClient_Sequences/ProjectM.Gameplay.Systems.<>c__DisplayClass_RemoveActiveInteractableSequences <>c__DisplayClass_RemoveActiveInteractableSequences = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.InteractSystemClient_Sequences/ProjectM.Gameplay.Systems.<>c__DisplayClass_RemoveActiveInteractableSequences>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_RemoveActiveInteractableSequences.OriginalLambdaBody()

		.WriteBack(entity, local3, local3) //(Entity entity, T& lambdaComponent, T& originalComponent)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractSystemClient_Sequences/ProjectM.Gameplay.Systems.<>c__DisplayClass_RemoveActiveInteractableSequences
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 88 = 88
		ulong local4 = 0

		ProjectM.Gameplay.Systems.InteractSystemClient_Sequences/ProjectM.Gameplay.Systems.<>c__DisplayClass_RemoveActiveInteractableSequences/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.Gameplay.Systems.InteractSystemClient_Sequences/ProjectM.Gameplay.Systems.<>c__DisplayClass_RemoveActiveInteractableSequences._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractSystemClient_Sequences/ProjectM.Gameplay.Systems.<>c__DisplayClass_RemoveActiveInteractableSequences
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.InteractSystemClient_Sequences componentSystem, ProjectM.Gameplay.Systems.InteractSystemClient_Sequences/<>c__DisplayClass5_0& displayClass)
		ProjectM.Gameplay.Systems.InteractSystemClient_Sequences <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		EntityCommandBufferSafe destroyCommandBuffer = displayClass.destroyCommandBuffer
		this.destroyCommandBuffer = destroyCommandBuffer
		this.prefabMap = constant1
		return


