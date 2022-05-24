Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.AreaSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<ProjectM.AreaSequence>& areaSequences, Unity.Transforms.Translation& translation, Unity.Transforms.Rotation& rotation, ProjectM.EntityOwner& entityOwner)
		ulong local6 = 0
		ulong local7 = 0

		System.Int32 length = areaSequences.Length

		if (length > 0)

		    T item = areaSequences.Item
		      = .

		    System.Boolean isEmpty = .IsEmpty

		    if (isEmpty != False)

		        [instruction error - managed method being called is null]

		        System.Boolean boolean = this.TryGetValue(isEmpty, local7) //(TKey key, TValue& item)

		        if (boolean != False)
		            ProjectM.AreaSequenceSystem <>4__this = this.<>4__this

		            Unity.Entities.EntityManager entityManager = <>4__this.EntityManager
		              = translation.

		            ProjectM.SequenceState sequenceState = ProjectM.SequenceUtility.PlaySequence()
		        endif
                

		        System.Boolean isEmpty2 = .IsEmpty

		        if (isEmpty2 != False)
                    goto INSN_184715B52
                endif
		        ProjectM.AreaSequenceSystem <>4__this2 = this.<>4__this

		        Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager

		        Unity.Collections.FixedString64 fixedString64 = Unity.Collections.FixedString64.op_Implicit()
		          = fixedString64.
		        System.Byte byte0014 = fixedString64.bytes.offset0016.byte0014
		        System.Byte byte00142 = fixedString64.bytes.offset0032.byte0014

		        ProjectM.SequenceStateExtensions.SetBlackboardInput<Unity.Mathematics.quaternion>()
		        ProjectM.AreaSequenceSystem <>4__this3 = this.<>4__this

		        Unity.Entities.EntityManager entityManager3 = <>4__this3.EntityManager

		        Unity.Collections.FixedString64 fixedString642 = Unity.Collections.FixedString64.op_Implicit()
		          = fixedString642.
		        System.Byte byte00143 = fixedString642.bytes.offset0016.byte0014
		        System.Byte byte00144 = fixedString642.bytes.offset0032.byte0014

		        ProjectM.SequenceStateExtensions.SetBlackboardInput<Unity.Entities.Entity>()
		        ProjectM.AreaSequenceSystem <>4__this4 = this.<>4__this

		        Unity.Entities.EntityManager entityManager4 = <>4__this4.EntityManager

		        Unity.Collections.FixedString64 fixedString643 = Unity.Collections.FixedString64.op_Implicit()
		          = fixedString643.
		        System.Byte byte00145 = fixedString643.bytes.offset0016.byte0014
		        System.Byte byte00146 = fixedString643.bytes.offset0032.byte0014
		          = translation.

		        ProjectM.SequenceStateExtensions.SetBlackboardInput<Unity.Mathematics.float3>()
		        ProjectM.AreaSequenceSystem <>4__this5 = this.<>4__this

		        Unity.Entities.EntityManager entityManager5 = <>4__this5.EntityManager

		        Unity.Collections.FixedString64 fixedString644 = Unity.Collections.FixedString64.op_Implicit()
		          = fixedString644.
		        System.Byte byte00147 = fixedString644.bytes.offset0016.byte0014
		        System.Byte byte00148 = fixedString644.bytes.offset0032.byte0014

		        ProjectM.SequenceStateExtensions.SetBlackboardInput<System.Single>()
		        ProjectM.AreaSequenceSystem <>4__this6 = this.<>4__this

		        Unity.Entities.EntityManager entityManager6 = <>4__this6.EntityManager

		        System.Boolean boolean2 = <>4__this6.HasComponent<ProjectM.HitColliderCast>(entity) //(Entity entity)

		        if (boolean2 == False)
                    goto INSN_184715B4B
                endif
		        ProjectM.AreaSequenceSystem <>4__this7 = this.<>4__this
		        ulong local62 = 0

		        Unity.Entities.EntityManager entityManager7 = <>4__this7.EntityManager

		        Unity.Entities.DynamicBuffer`1<ProjectM.HitColliderCast> buffer = <>4__this7.GetBuffer<ProjectM.HitColliderCast>(local62) //(Entity entity)

		        T item2 = <>4__this7.Item
		        ProjectM.AreaSequenceSystem <>4__this8 = this.<>4__this
		          = .

		        Unity.Entities.EntityManager entityManager8 = <>4__this8.EntityManager

		        Unity.Collections.FixedString64 fixedString645 = Unity.Collections.FixedString64.op_Implicit()
		          = fixedString645.
		        System.Byte byte00149 = fixedString645.bytes.offset0016.byte0014

		        ProjectM.SequenceStateExtensions.SetBlackboardInput<System.Single>()

		        INSN_184715B4B:

		        INSN_184715B52:
		        ProjectM.AreaSequenceSystem <>4__this9 = this.<>4__this
		        ulong local77 = 0

		        Unity.Entities.EntityManager entityManager9 = <>4__this9.EntityManager

		        Unity.Entities.DynamicBuffer`1<ProjectM.AreaSequence> buffer2 = <>4__this9.GetBuffer<ProjectM.AreaSequence>(local77) //(Entity entity)
		        local7 += 1
		        areaSequences.m_Buffer = constant66

		        System.Int32 length2 = areaSequences.Length
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AreaSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.AreaSequenceSystem/<>c__DisplayClass2_0& displayClass)
		this.prefabLookupMap = constant1
		ProjectM.AreaSequenceSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this



	Generated Pseudocode:

	Declaring Type: ProjectM.AreaSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.AreaSequenceSystem/<>c__DisplayClass2_0& displayClass)
		displayClass.prefabLookupMap = constant1
		ProjectM.AreaSequenceSystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this



	Generated Pseudocode:

	Declaring Type: ProjectM.AreaSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.AreaSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.AreaSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.AreaSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.AreaSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		T t = .For()
		  = .

		T t2 = .For()

		ProjectM.EntityOwner entityOwner = .For(entity, local3) //(Entity entity, T& originalComponent)

		ProjectM.AreaSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.AreaSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_OnUpdate_LambdaJob0.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AreaSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		ulong local4 = 0

		ProjectM.AreaSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/StructuralChangeRuntime<Unity.Transforms.Translation> runtime_translation = runtimes.runtime_translation
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/StructuralChangeRuntime<Unity.Transforms.Rotation> runtime_rotation = runtimes.runtime_rotation
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/StructuralChangeRuntime<ProjectM.EntityOwner> runtime_entityOwner = runtimes.runtime_entityOwner
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.AreaSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AreaSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.AreaSequenceSystem componentSystem, ProjectM.AreaSequenceSystem/<>c__DisplayClass2_0& displayClass)
		this.prefabLookupMap = constant1
		ProjectM.AreaSequenceSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this


