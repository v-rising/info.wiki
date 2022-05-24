Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.TargetAOESequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<ProjectM.TargetAOESequence>& targetAOESequences, ProjectM.TargetAoE& targetAOE, Unity.Transforms.Translation& translation, Unity.Transforms.Rotation& rotation, ProjectM.Age& age, ProjectM.LifeTime& lifeTime, ProjectM.EntityOwner& entityOwner)
		ulong local9 = 0
		ulong local10 = 0

		System.Int32 length = targetAOESequences.Length

		if (length > 0)

		    T item = targetAOESequences.Item

		    System.Boolean isEmpty = .IsEmpty

		    if (isEmpty != False)

		        [instruction error - managed method being called is null]

		        System.Boolean boolean = this.TryGetValue(isEmpty, local10) //(TKey key, TValue& item)

		        if (boolean != False)
		            ProjectM.TargetAOESequenceSystem <>4__this = this.<>4__this

		            Unity.Entities.EntityManager entityManager = <>4__this.EntityManager
		              = targetAOE.

		            ProjectM.SequenceState sequenceState = ProjectM.SequenceUtility.PlaySequence()
		        endif
                

		        System.Boolean isEmpty2 = .IsEmpty

		        if (isEmpty2 != False)
                    goto INSN_181D0B0E3
                endif

		        System.Single single = .Evaluate()
		        ProjectM.TargetAOESequenceSystem <>4__this2 = this.<>4__this

		        Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager

		        Unity.Collections.FixedString64 fixedString64 = Unity.Collections.FixedString64.op_Implicit()
		          = fixedString64.
		        System.Byte byte0014 = fixedString64.bytes.offset0032.byte0014

		        ProjectM.SequenceStateExtensions.SetBlackboardInput<System.Single>()
		        ProjectM.TargetAOESequenceSystem <>4__this3 = this.<>4__this

		        Unity.Entities.EntityManager entityManager3 = <>4__this3.EntityManager

		        Unity.Collections.FixedString64 fixedString642 = Unity.Collections.FixedString64.op_Implicit()
		          = fixedString642.
		        System.Byte byte00142 = fixedString642.bytes.offset0032.byte0014

		        ProjectM.SequenceStateExtensions.SetBlackboardInput<System.Single>()
		        ProjectM.TargetAOESequenceSystem <>4__this4 = this.<>4__this

		        Unity.Entities.EntityManager entityManager4 = <>4__this4.EntityManager

		        Unity.Collections.FixedString64 fixedString643 = Unity.Collections.FixedString64.op_Implicit()
		          = fixedString643.
		        System.Byte byte00143 = fixedString643.bytes.offset0032.byte0014
		          = targetAOE.

		        ProjectM.SequenceStateExtensions.SetBlackboardInput<Unity.Mathematics.float3>()
		        ProjectM.TargetAOESequenceSystem <>4__this5 = this.<>4__this

		        Unity.Entities.EntityManager entityManager5 = <>4__this5.EntityManager

		        Unity.Collections.FixedString64 fixedString644 = Unity.Collections.FixedString64.op_Implicit()
		          = fixedString644.
		        System.Byte byte00144 = fixedString644.bytes.offset0032.byte0014

		        ProjectM.SequenceStateExtensions.SetBlackboardInput<Unity.Mathematics.float3>()
		        ProjectM.TargetAOESequenceSystem <>4__this6 = this.<>4__this

		        Unity.Entities.EntityManager entityManager6 = <>4__this6.EntityManager

		        Unity.Collections.FixedString64 fixedString645 = Unity.Collections.FixedString64.op_Implicit()
		          = fixedString645.
		        System.Byte byte00145 = fixedString645.bytes.offset0032.byte0014

		        ProjectM.SequenceStateExtensions.SetBlackboardInput<System.Single>()
		        ProjectM.TargetAOESequenceSystem <>4__this7 = this.<>4__this

		        Unity.Entities.EntityManager entityManager7 = <>4__this7.EntityManager

		        Unity.Collections.FixedString64 fixedString646 = Unity.Collections.FixedString64.op_Implicit()
		          = fixedString646.
		        System.Byte byte00146 = fixedString646.bytes.offset0032.byte0014

		        ProjectM.SequenceStateExtensions.SetBlackboardInput<Unity.Mathematics.quaternion>()
		        ProjectM.TargetAOESequenceSystem <>4__this8 = this.<>4__this

		        Unity.Entities.EntityManager entityManager8 = <>4__this8.EntityManager

		        Unity.Collections.FixedString64 fixedString647 = Unity.Collections.FixedString64.op_Implicit()
		          = fixedString647.
		        System.Byte byte00147 = fixedString647.bytes.offset0032.byte0014

		        ProjectM.SequenceStateExtensions.SetBlackboardInput<Unity.Entities.Entity>()
		        ProjectM.TargetAOESequenceSystem <>4__this9 = this.<>4__this

		        Unity.Entities.EntityManager entityManager9 = <>4__this9.EntityManager

		        Unity.Collections.FixedString64 fixedString648 = Unity.Collections.FixedString64.op_Implicit()
		          = fixedString648.

		        ProjectM.SequenceStateExtensions.SetBlackboardInput<System.Single>()
		        ProjectM.TargetAOESequenceSystem <>4__this10 = this.<>4__this

		        Unity.Entities.EntityManager entityManager10 = <>4__this10.EntityManager

		        System.Boolean boolean2 = <>4__this10.HasComponent<ProjectM.HitColliderCast>(entity) //(Entity entity)

		        if (boolean2 == False)
                    goto INSN_181D0B0DC
                endif
		        ProjectM.TargetAOESequenceSystem <>4__this11 = this.<>4__this
		        ulong local107 = 0

		        Unity.Entities.EntityManager entityManager11 = <>4__this11.EntityManager

		        Unity.Entities.DynamicBuffer`1<ProjectM.HitColliderCast> buffer = <>4__this11.GetBuffer<ProjectM.HitColliderCast>(local107) //(Entity entity)

		        T item2 = <>4__this11.Item
		        ProjectM.TargetAOESequenceSystem <>4__this12 = this.<>4__this
		          = .

		        Unity.Entities.EntityManager entityManager12 = <>4__this12.EntityManager

		        Unity.Collections.FixedString64 fixedString649 = Unity.Collections.FixedString64.op_Implicit()
		          = fixedString649.

		        ProjectM.SequenceStateExtensions.SetBlackboardInput<System.Single>()

		        INSN_181D0B0DC:

		        INSN_181D0B0E3:
		        ProjectM.TargetAOESequenceSystem <>4__this13 = this.<>4__this
		        ulong local122 = 0

		        Unity.Entities.EntityManager entityManager13 = <>4__this13.EntityManager

		        Unity.Entities.DynamicBuffer`1<ProjectM.TargetAOESequence> buffer2 = <>4__this13.GetBuffer<ProjectM.TargetAOESequence>(local122) //(Entity entity)
		        targetAOESequences.m_Buffer = constant94

		        targetAOESequences.set_Item(local10, entity) //(Int32 index, T value)
		        local10 += 1

		        System.Int32 length2 = targetAOESequences.Length
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TargetAOESequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.TargetAOESequenceSystem/<>c__DisplayClass2_0& displayClass)
		this.prefabLookupMap = constant1
		ProjectM.TargetAOESequenceSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		ProjectM.CurveCollection curveDataMap = displayClass.curveDataMap
		this.curveDataMap = curveDataMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TargetAOESequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.TargetAOESequenceSystem/<>c__DisplayClass2_0& displayClass)
		displayClass.prefabLookupMap = constant1
		ProjectM.TargetAOESequenceSystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this
		ProjectM.CurveCollection curveDataMap = this.curveDataMap
		displayClass.curveDataMap = curveDataMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TargetAOESequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.TargetAOESequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.TargetAOESequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0
		ulong local4 = 0

		ProjectM.TargetAOESequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.TargetAOESequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		ProjectM.TargetAOESequence targetAOESequence = .For()
		  = targetAOESequence.
		  = targetAOESequence.

		T t = .For()

		T t2 = .For()

		ProjectM.Age age = .For()

		ProjectM.LifeTime lifeTime = .For()

		ProjectM.EntityOwner entityOwner = .For(entity, local4) //(Entity entity, T& originalComponent)

		ProjectM.TargetAOESequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.TargetAOESequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_OnUpdate_LambdaJob0.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TargetAOESequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		ulong local4 = 0

		ProjectM.TargetAOESequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		this._runtimes = 0
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.TargetAOESequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TargetAOESequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.TargetAOESequenceSystem componentSystem, ProjectM.TargetAOESequenceSystem/<>c__DisplayClass2_0& displayClass)
		this.prefabLookupMap = constant1
		ProjectM.TargetAOESequenceSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		ProjectM.CurveCollection curveDataMap = displayClass.curveDataMap
		this.curveDataMap = curveDataMap
		return


