Type: <>c__DisplayClass_BlueprintDestroySequences


	Generated Pseudocode:

	Declaring Type: ProjectM.BlueprintDestroySystem/ProjectM.<>c__DisplayClass_BlueprintDestroySequences
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.BlueprintData& blueprintData, ProjectM.DismantleDestroyData& destroyData)

		if (destroyData.WasDismantled == False)
		    ProjectM.SequenceGUID destroyedSequence = blueprintData.DestroyedSequence

		    [instruction error - managed method being called is null]
		    System.Int32 local8 = destroyedSequence.GuidHash

		    System.Boolean boolean = this.TryGetValue()

		    if (boolean != False)
		        ProjectM.BlueprintDestroySystem <>4__this = this.<>4__this

		        Unity.Entities.EntityManager entityManager = <>4__this.EntityManager
		        ProjectM.BlueprintDestroySystem <>4__this2 = this.<>4__this

		        Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager

		        Unity.Transforms.Translation componentData = .GetComponentData<Unity.Transforms.Translation>()
		        ProjectM.BlueprintDestroySystem <>4__this3 = this.<>4__this
		          = componentData.

		        Unity.Entities.EntityManager entityManager3 = <>4__this3.EntityManager

		        Unity.Transforms.Rotation componentData2 = .GetComponentData<Unity.Transforms.Rotation>()

		        ProjectM.SequenceState sequenceState = ProjectM.SequenceUtility.PlaySequence()
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BlueprintDestroySystem/ProjectM.<>c__DisplayClass_BlueprintDestroySequences
	System.Void ReadFromDisplayClass(ProjectM.BlueprintDestroySystem/<>c__DisplayClass2_0& displayClass)
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabMap = displayClass.prefabMap
		this.prefabMap = prefabMap
		ProjectM.BlueprintDestroySystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this



	Generated Pseudocode:

	Declaring Type: ProjectM.BlueprintDestroySystem/ProjectM.<>c__DisplayClass_BlueprintDestroySequences
	System.Void WriteToDisplayClass(ProjectM.BlueprintDestroySystem/<>c__DisplayClass2_0& displayClass)
		displayClass.prefabMap = constant1
		ProjectM.BlueprintDestroySystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this



	Generated Pseudocode:

	Declaring Type: ProjectM.BlueprintDestroySystem/ProjectM.<>c__DisplayClass_BlueprintDestroySequences
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.BlueprintDestroySystem/ProjectM.<>c__DisplayClass_BlueprintDestroySequences._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.BlueprintDestroySystem/ProjectM.<>c__DisplayClass_BlueprintDestroySequences
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.BlueprintDestroySystem/ProjectM.<>c__DisplayClass_BlueprintDestroySequences/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.BlueprintDestroySystem/ProjectM.<>c__DisplayClass_BlueprintDestroySequences/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		T t = .For()
		  = .
		  = .
		  = .

		T t2 = .For()

		ProjectM.BlueprintDestroySystem/ProjectM.<>c__DisplayClass_BlueprintDestroySequences <>c__DisplayClass_BlueprintDestroySequences = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.BlueprintDestroySystem/ProjectM.<>c__DisplayClass_BlueprintDestroySequences>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_BlueprintDestroySequences.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BlueprintDestroySystem/ProjectM.<>c__DisplayClass_BlueprintDestroySequences
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 104 = 104
		ulong local4 = 0

		ProjectM.BlueprintDestroySystem/ProjectM.<>c__DisplayClass_BlueprintDestroySequences/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		System.Int32 _typeIndex = runtimes.runtime_blueprintData._typeIndex
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.BlueprintDestroySystem/ProjectM.<>c__DisplayClass_BlueprintDestroySequences._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BlueprintDestroySystem/ProjectM.<>c__DisplayClass_BlueprintDestroySequences
	System.Void ScheduleTimeInitialize(ProjectM.BlueprintDestroySystem componentSystem, ProjectM.BlueprintDestroySystem/<>c__DisplayClass2_0& displayClass)
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabMap = displayClass.prefabMap
		this.prefabMap = prefabMap
		ProjectM.BlueprintDestroySystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this


