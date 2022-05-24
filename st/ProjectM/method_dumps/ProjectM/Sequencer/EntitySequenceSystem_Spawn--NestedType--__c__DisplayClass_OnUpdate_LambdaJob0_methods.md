Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.EntitySequenceSystem_Spawn/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<ProjectM.EntitySequence>& entitySequences, Unity.Entities.DynamicBuffer`1<ProjectM.SpawnEntitySequence>& spawnSequences)
		ulong local4 = 0

		System.Int32 length = spawnSequences.Length

		if (length > 0)

		    ProjectM.SpawnEntitySequence item = spawnSequences.Item

		    [instruction error - managed method being called is null]
		    ProjectM.SequenceGUID local8 = item.SequenceGuid

		    System.Boolean boolean = this.TryGetValue(local8, local4) //(TKey key, TValue& item)

		    if (boolean != False)
		        ProjectM.Sequencer.EntitySequenceSystem_Spawn <>4__this = this.<>4__this

		        Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		        Unity.Entities.Entity entity = .Instantiate(local4) //(Entity srcEntity)
		        ProjectM.Sequencer.EntitySequenceSystem_Spawn <>4__this2 = this.<>4__this

		        Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager

		        System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Attach' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		        Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		        ulong local22 = 0
		        ulong local23 = 0

		        ..ctor(componentType) //(ComponentType a)

		        .AddComponents(entity, local23) //(Entity entity, ComponentTypes types)
		        ProjectM.Sequencer.EntitySequenceSystem_Spawn <>4__this3 = this.<>4__this

		        Unity.Entities.EntityManager entityManager3 = <>4__this3.EntityManager

		        ..ctor(entity) //(Entity parent)

		        .SetComponentData<ProjectM.Attach>()
		        ProjectM.Sequencer.EntitySequenceSystem_Spawn <>4__this4 = this.<>4__this

		        Unity.Entities.EntityManager entityManager4 = <>4__this4.EntityManager

		        Unity.Entities.DynamicBuffer`1<ProjectM.EntitySequence> buffer = <>4__this4.GetBuffer<ProjectM.EntitySequence>()
		        entitySequences.m_Buffer = constant37

		        System.Int32 int32 = entitySequences.Add(entity) //(T elem)
		    endif
            
		    ProjectM.Sequencer.EntitySequenceSystem_Spawn <>4__this5 = this.<>4__this

		    Unity.Entities.EntityManager entityManager5 = <>4__this5.EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.SpawnEntitySequence> buffer2 = <>4__this5.GetBuffer<ProjectM.SpawnEntitySequence>()
		    local4 += 1
		    spawnSequences.m_Buffer = constant42

		    System.Int32 length2 = spawnSequences.Length
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.EntitySequenceSystem_Spawn/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Sequencer.EntitySequenceSystem_Spawn/<>c__DisplayClass2_0& displayClass)
		this.prefabMap = constant1
		ProjectM.Sequencer.EntitySequenceSystem_Spawn <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.EntitySequenceSystem_Spawn/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Sequencer.EntitySequenceSystem_Spawn/<>c__DisplayClass2_0& displayClass)
		displayClass.prefabMap = constant1
		ProjectM.Sequencer.EntitySequenceSystem_Spawn <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.EntitySequenceSystem_Spawn/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Sequencer.EntitySequenceSystem_Spawn/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.EntitySequenceSystem_Spawn/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.Sequencer.EntitySequenceSystem_Spawn/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Sequencer.EntitySequenceSystem_Spawn/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		Unity.Entities.DynamicBuffer`1<T> dynamicBuffer2 = .For()

		ProjectM.Sequencer.EntitySequenceSystem_Spawn/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Sequencer.EntitySequenceSystem_Spawn/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_OnUpdate_LambdaJob0.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.EntitySequenceSystem_Spawn/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 88 = 88
		ulong local4 = 0

		ProjectM.Sequencer.EntitySequenceSystem_Spawn/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.Sequencer.EntitySequenceSystem_Spawn/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.EntitySequenceSystem_Spawn/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Sequencer.EntitySequenceSystem_Spawn componentSystem, ProjectM.Sequencer.EntitySequenceSystem_Spawn/<>c__DisplayClass2_0& displayClass)
		this.prefabMap = constant1
		ProjectM.Sequencer.EntitySequenceSystem_Spawn <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this


