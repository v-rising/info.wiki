Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.TargetAoE_DestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<ProjectM.TargetAOESequence>& tAOESequences, ProjectM.TargetAoE& targetAoE, ProjectM.Age& age, ProjectM.LifeTime& lifeTime, Unity.Transforms.Rotation& rotation)
		ulong local7 = 0
		ulong local8 = 0

		System.Int32 length = tAOESequences.Length

		if (length > 0)

		    T item = tAOESequences.Item

		    [instruction error - managed method being called is null]

		    System.Boolean boolean = this.TryGetValue(item, local8) //(TKey key, TValue& item)

		    if (boolean != False)
		        ProjectM.TargetAoE_DestroySystem <>4__this = this.<>4__this

		        Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		        ProjectM.SequenceState sequenceState = ProjectM.SequenceUtility.PlaySequence()
		        ProjectM.TargetAoE_DestroySystem <>4__this2 = this.<>4__this

		        Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager

		        System.Boolean boolean2 = <>4__this2.HasComponent<ProjectM.HitColliderCast>(entity) //(Entity entity)
		        ProjectM.TargetAoE_DestroySystem <>4__this3 = this.<>4__this

		        if (boolean2 == False)

		            Unity.Entities.EntityManager entityManager3 = <>4__this3.EntityManager

		            Unity.Collections.FixedString64 fixedString64 = Unity.Collections.FixedString64.op_Implicit()
		              = fixedString64.
		            System.Byte byte0014 = fixedString64.bytes.offset0016.byte0014
		            System.Byte byte00142 = fixedString64.bytes.offset0032.byte0014
		        else
		            ulong local31 = 0

		            Unity.Entities.EntityManager entityManager4 = <>4__this3.EntityManager

		            Unity.Entities.DynamicBuffer`1<ProjectM.HitColliderCast> buffer = <>4__this3.GetBuffer<ProjectM.HitColliderCast>(local31) //(Entity entity)

		            T item2 = <>4__this3.Item
		              = .
		              = .
		              = .
		              = .
		              = .

		            if (item2 != 2)

		                T item3 = <>4__this3.Item
		                  = .
		                  = .
		                  = .
		                  = .
		                  = .

		                if (item3 != 0)

		                    T item4 = <>4__this3.Item
		                      = .
		                      = .
		                      = .
		                      = .
		                      = .

		                    if (item4 != 1)
                                goto INSN_181C48C82
                            endif
		                    ProjectM.TargetAoE_DestroySystem <>4__this4 = this.<>4__this

		                    Unity.Entities.EntityManager entityManager5 = <>4__this4.EntityManager

		                    Unity.Collections.FixedString64 fixedString642 = Unity.Collections.FixedString64.op_Implicit()
		                      = fixedString642.
		                    System.Byte byte00143 = fixedString642.bytes.offset0016.byte0014
		                    System.Byte byte00144 = fixedString642.bytes.offset0032.byte0014

		                    T item5 = <>4__this4.Item
		                      = .
		                else
		                    ProjectM.TargetAoE_DestroySystem <>4__this5 = this.<>4__this

		                    Unity.Entities.EntityManager entityManager6 = <>4__this5.EntityManager

		                    Unity.Collections.FixedString64 fixedString643 = Unity.Collections.FixedString64.op_Implicit()
		                      = fixedString643.
		                    System.Byte byte00145 = fixedString643.bytes.offset0016.byte0014
		                    System.Byte byte00146 = fixedString643.bytes.offset0032.byte0014

		                    T item6 = <>4__this5.Item
		                      = .
		                      = .
		                      = .
		                      = .
		                      = .
		                else
		                    ProjectM.TargetAoE_DestroySystem <>4__this6 = this.<>4__this

		                    Unity.Entities.EntityManager entityManager7 = <>4__this6.EntityManager

		                    Unity.Collections.FixedString64 fixedString644 = Unity.Collections.FixedString64.op_Implicit()
		                      = fixedString644.
		                    System.Byte byte00147 = fixedString644.bytes.offset0016.byte0014
		                    System.Byte byte00148 = fixedString644.bytes.offset0032.byte0014

		                    T item7 = <>4__this6.Item
		                      = .
		                endif
                        
		                  = .
		                  = .
		                  = .
		                  = .
		            endif
                    

		            ProjectM.SequenceStateExtensions.SetBlackboardInput<System.Single>()

		            INSN_181C48C82:
		            ProjectM.TargetAoE_DestroySystem <>4__this7 = this.<>4__this

		            Unity.Entities.EntityManager entityManager8 = <>4__this7.EntityManager

		            System.Boolean boolean3 = <>4__this7.HasComponent<ProjectM.LastTranslation>(entity) //(Entity entity)

		            if (boolean3 == False)
                        goto INSN_181C48CFE
                    endif
		            ProjectM.TargetAoE_DestroySystem <>4__this8 = this.<>4__this

		            Unity.Entities.EntityManager entityManager9 = <>4__this8.EntityManager

		            <>4__this8.SetComponentData<ProjectM.LastTranslation>()

		            INSN_181C48CFE:
		            ProjectM.TargetAoE_DestroySystem <>4__this9 = this.<>4__this

		            Unity.Entities.EntityManager entityManager10 = <>4__this9.EntityManager

		            <>4__this9.SetComponentData<Unity.Transforms.Translation>()
		        endif
                
		        ProjectM.TargetAoE_DestroySystem <>4__this10 = this.<>4__this
		        ulong local85 = 0

		        Unity.Entities.EntityManager entityManager11 = <>4__this10.EntityManager

		        Unity.Entities.DynamicBuffer`1<ProjectM.TargetAOESequence> buffer2 = <>4__this10.GetBuffer<ProjectM.TargetAOESequence>(local85) //(Entity entity)
		        local8 += 1
		        tAOESequences.m_Buffer = constant74

		        System.Int32 length2 = tAOESequences.Length
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TargetAoE_DestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.TargetAoE_DestroySystem/<>c__DisplayClass2_0& displayClass)
		this.prefabLookupMap = constant1
		ProjectM.TargetAoE_DestroySystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this



	Generated Pseudocode:

	Declaring Type: ProjectM.TargetAoE_DestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.TargetAoE_DestroySystem/<>c__DisplayClass2_0& displayClass)
		displayClass.prefabLookupMap = constant1
		ProjectM.TargetAoE_DestroySystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this



	Generated Pseudocode:

	Declaring Type: ProjectM.TargetAoE_DestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.TargetAoE_DestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.TargetAoE_DestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.TargetAoE_DestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.TargetAoE_DestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		T t = .For()
		  = .
		  = .
		  = .

		ProjectM.Age age = .For()

		ProjectM.LifeTime lifeTime = .For()

		T t2 = .For()

		ProjectM.TargetAoE_DestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.TargetAoE_DestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_OnUpdate_LambdaJob0.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TargetAoE_DestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		ulong local4 = 0

		ProjectM.TargetAoE_DestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/StructuralChangeRuntime<ProjectM.TargetAoE> runtime_targetAoE = runtimes.runtime_targetAoE
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/StructuralChangeRuntime<ProjectM.Age> runtime_age = runtimes.runtime_age
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/StructuralChangeRuntime<ProjectM.LifeTime> runtime_lifeTime = runtimes.runtime_lifeTime
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/StructuralChangeRuntime<Unity.Transforms.Rotation> runtime_rotation = runtimes.runtime_rotation
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.TargetAoE_DestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TargetAoE_DestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.TargetAoE_DestroySystem componentSystem, ProjectM.TargetAoE_DestroySystem/<>c__DisplayClass2_0& displayClass)
		this.prefabLookupMap = constant1
		ProjectM.TargetAoE_DestroySystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this


