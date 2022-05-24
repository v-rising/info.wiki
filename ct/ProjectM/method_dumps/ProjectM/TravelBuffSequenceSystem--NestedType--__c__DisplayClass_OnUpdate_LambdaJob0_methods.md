Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.TravelBuffSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<ProjectM.TravelBuffSequence>& travelSequences, ProjectM.TravelBuff& travelBuff, Unity.Transforms.Translation& translation, Unity.Transforms.Rotation& rotation, ProjectM.Age& age, ProjectM.LifeTime& lifeTime, ProjectM.Buff& buff)
		ulong local9 = 0
		ulong local10 = 0

		System.Int32 length = travelSequences.Length

		if (length > 0)

		    T item = travelSequences.Item
		      = .

		    Unity.Entities.EntityManager entityManager = .EntityManager

		    System.Boolean boolean = .HasComponent<Stunlock.Sequencer.SequenceInstance>()

		    if (boolean == False)

		        [instruction error - managed method being called is null]

		        System.Boolean boolean2 = .TryGetValue()

		        if (boolean2 != False)

		            Unity.Entities.EntityManager entityManager2 = .EntityManager
		              = travelBuff.

		            ProjectM.SequenceState sequenceState = ProjectM.SequenceUtility.PlaySequence()
		        endif
                

		        Unity.Entities.EntityManager entityManager3 = .EntityManager

		        System.Boolean boolean3 = .HasComponent<Stunlock.Sequencer.SequenceInstance>()

		        if (boolean3 == False)
                    goto INSN_181D0B9A7
                endif

		        Unity.Entities.EntityManager entityManager4 = .EntityManager

		        Unity.Collections.FixedString64 fixedString64 = Unity.Collections.FixedString64.op_Implicit()
		          = fixedString64.
		        System.Byte byte0014 = fixedString64.bytes.offset0016.byte0014
		        System.Byte byte00142 = fixedString64.bytes.offset0032.byte0014

		        ProjectM.SequenceStateExtensions.SetBlackboardInput<System.Single>()

		        Unity.Entities.EntityManager entityManager5 = .EntityManager

		        Unity.Collections.FixedString64 fixedString642 = Unity.Collections.FixedString64.op_Implicit()
		          = fixedString642.
		        System.Byte byte00143 = fixedString642.bytes.offset0016.byte0014
		        System.Byte byte00144 = fixedString642.bytes.offset0032.byte0014
		          = travelBuff.

		        ProjectM.SequenceStateExtensions.SetBlackboardInput<Unity.Mathematics.float3>()

		        Unity.Entities.EntityManager entityManager6 = .EntityManager

		        Unity.Collections.FixedString64 fixedString643 = Unity.Collections.FixedString64.op_Implicit()
		          = fixedString643.
		        System.Byte byte00145 = fixedString643.bytes.offset0016.byte0014
		        System.Byte byte00146 = fixedString643.bytes.offset0032.byte0014

		        ProjectM.SequenceStateExtensions.SetBlackboardInput<Unity.Mathematics.float3>()

		        Unity.Entities.EntityManager entityManager7 = .EntityManager

		        Unity.Collections.FixedString64 fixedString644 = Unity.Collections.FixedString64.op_Implicit()
		          = fixedString644.
		        System.Byte byte00147 = fixedString644.bytes.offset0016.byte0014
		        System.Byte byte00148 = fixedString644.bytes.offset0032.byte0014

		        ProjectM.SequenceStateExtensions.SetBlackboardInput<System.Single>()

		        Unity.Entities.EntityManager entityManager8 = .EntityManager

		        Unity.Collections.FixedString64 fixedString645 = Unity.Collections.FixedString64.op_Implicit()
		          = fixedString645.
		        System.Byte byte00149 = fixedString645.bytes.offset0016.byte0014
		        System.Byte byte001410 = fixedString645.bytes.offset0032.byte0014

		        ProjectM.SequenceStateExtensions.SetBlackboardInput<System.Single>()

		        Unity.Entities.EntityManager entityManager9 = .EntityManager

		        Unity.Collections.FixedString64 fixedString646 = Unity.Collections.FixedString64.op_Implicit()
		          = fixedString646.
		        System.Byte byte001411 = fixedString646.bytes.offset0016.byte0014
		        System.Byte byte001412 = fixedString646.bytes.offset0032.byte0014

		        ProjectM.SequenceStateExtensions.SetBlackboardInput<Unity.Mathematics.quaternion>()

		        Unity.Entities.EntityManager entityManager10 = .EntityManager

		        Unity.Collections.FixedString64 fixedString647 = Unity.Collections.FixedString64.op_Implicit()
		          = fixedString647.
		        System.Byte byte001413 = fixedString647.bytes.offset0016.byte0014
		        System.Byte byte001414 = fixedString647.bytes.offset0032.byte0014

		        ProjectM.SequenceStateExtensions.SetBlackboardInput<Unity.Entities.Entity>()

		        Unity.Entities.EntityManager entityManager11 = .EntityManager

		        Unity.Collections.FixedString64 fixedString648 = Unity.Collections.FixedString64.op_Implicit()
		          = fixedString648.
		        System.Byte byte001415 = fixedString648.bytes.offset0016.byte0014

		        ProjectM.SequenceStateExtensions.SetBlackboardInput<Unity.Entities.Entity>()

		        INSN_181D0B9A7:
		        ulong local91 = 0

		        Unity.Entities.EntityManager entityManager12 = .EntityManager

		        Unity.Entities.DynamicBuffer`1<ProjectM.TravelBuffSequence> buffer = .GetBuffer<ProjectM.TravelBuffSequence>(local91) //(Entity entity)
		        travelSequences.m_Buffer = constant95

		        travelSequences.set_Item(local10, entity) //(Int32 index, T value)
		        local10 += 1

		        System.Int32 length2 = travelSequences.Length
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TravelBuffSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.TravelBuffSequenceSystem/<>c__DisplayClass0_0& displayClass)
		this.<>4__this = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = displayClass.prefabLookupMap
		this.prefabLookupMap = prefabLookupMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TravelBuffSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.TravelBuffSequenceSystem/<>c__DisplayClass0_0& displayClass)
		displayClass.<>4__this = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = this.prefabLookupMap
		displayClass.prefabLookupMap = prefabLookupMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TravelBuffSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.TravelBuffSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.TravelBuffSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.TravelBuffSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.TravelBuffSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		ProjectM.TravelBuffSequence travelBuffSequence = .For()
		  = travelBuffSequence.
		  = travelBuffSequence.
		  = travelBuffSequence.

		T t = .For()

		T t2 = .For()

		ProjectM.Age age = .For()

		ProjectM.LifeTime lifeTime = .For()

		ProjectM.LifeTime lifeTime2 = .For()

		ProjectM.TravelBuffSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.TravelBuffSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_OnUpdate_LambdaJob0.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TravelBuffSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		ulong local4 = 0

		ProjectM.TravelBuffSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		this._runtimes = 0
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.TravelBuffSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TravelBuffSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.TravelBuffSequenceSystem componentSystem, ProjectM.TravelBuffSequenceSystem/<>c__DisplayClass0_0& displayClass)
		this.<>4__this = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = displayClass.prefabLookupMap
		this.prefabLookupMap = prefabLookupMap
		return


