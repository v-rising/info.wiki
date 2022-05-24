Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.ActivePylonstationSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Pylonstation& station, Unity.Transforms.Translation& translation, Unity.Transforms.Rotation& rotation)
		ulong local7 = 0
		  = station.

		if (station.State != 1)

		    System.Boolean isEmpty = .IsEmpty

		    if (isEmpty != False)

		        [instruction error - managed method being called is null]

		        System.Boolean boolean = this.TryGetValue(isEmpty, local7) //(TKey key, TValue& item)

		        if (boolean != False)
		            ProjectM.ActivePylonstationSequenceSystem <>4__this = this.<>4__this

		            Unity.Entities.EntityManager entityManager = <>4__this.EntityManager
		              = translation.

		            ProjectM.SequenceState sequenceState = ProjectM.SequenceUtility.PlaySequence()
		        endif
                

		        System.Boolean isEmpty2 = .IsEmpty

		        if (isEmpty2 != False)
                    goto INSN_184718A5E
                endif
		        ProjectM.ActivePylonstationSequenceSystem <>4__this2 = this.<>4__this

		        Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager

		        ProjectM.Shared.DestroyUtility.Destroy()
		    else

		        System.Boolean isEmpty3 = .IsEmpty

		        if (isEmpty3 != False)

		            [instruction error - managed method being called is null]

		            System.Boolean boolean2 = this.TryGetValue(isEmpty3, local7) //(TKey key, TValue& item)

		            if (boolean2 != False)
		                ProjectM.ActivePylonstationSequenceSystem <>4__this3 = this.<>4__this

		                Unity.Entities.EntityManager entityManager3 = <>4__this3.EntityManager
		                  = translation.

		                ProjectM.SequenceState sequenceState2 = ProjectM.SequenceUtility.PlaySequence()
		            else
		                ProjectM.ActivePylonstationSequenceSystem <>4__this4 = this.<>4__this

		                Unity.Entities.EntityManager entityManager4 = <>4__this4.EntityManager

		                Unity.Collections.FixedString64 fixedString64 = Unity.Collections.FixedString64.op_Implicit()
		                  = fixedString64.

		                ProjectM.SequenceStateExtensions.SetBlackboardInput<System.Single>()
		            endif
                    

		            System.Boolean isEmpty4 = <>4__this4.IsEmpty

		            if (isEmpty4 != False)
                        goto INSN_184718A5E
                    endif
		            ProjectM.ActivePylonstationSequenceSystem <>4__this5 = this.<>4__this

		            Unity.Entities.EntityManager entityManager5 = <>4__this5.EntityManager
		            ulong local59 = 0

		            ProjectM.Shared.DestroyUtility.Destroy()
		        endif
                
		        ProjectM.ActivePylonstationSequenceSystem <>4__this6 = this.<>4__this

		        Unity.Entities.EntityManager entityManager6 = <>4__this6.EntityManager

		        .SetComponentData<ProjectM.Pylonstation>(entity, local59) //(Entity entity, T componentData)
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ActivePylonstationSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.ActivePylonstationSequenceSystem/<>c__DisplayClass2_0& displayClass)
		this.prefabMap = constant1
		ProjectM.ActivePylonstationSequenceSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this



	Generated Pseudocode:

	Declaring Type: ProjectM.ActivePylonstationSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.ActivePylonstationSequenceSystem/<>c__DisplayClass2_0& displayClass)
		displayClass.prefabMap = constant1
		ProjectM.ActivePylonstationSequenceSystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this



	Generated Pseudocode:

	Declaring Type: ProjectM.ActivePylonstationSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ActivePylonstationSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.ActivePylonstationSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		System.Int32 96 = 96
		System.Int32 96 = 96
		ulong local5 = 0

		ProjectM.ActivePylonstationSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ActivePylonstationSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		T t = .For()
		  = .
		  = .
		  = .
		  = .
		  = .

		T t2 = .For()
		  = .

		T t3 = .For()

		ProjectM.ActivePylonstationSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ActivePylonstationSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_OnUpdate_LambdaJob0.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ActivePylonstationSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 120 = 120
		ulong local4 = 0

		ProjectM.ActivePylonstationSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		System.Int32 _typeIndex = runtimes.runtime_station._typeIndex
		System.Int32 _typeIndex2 = runtimes.runtime_translation._typeIndex
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.ActivePylonstationSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ActivePylonstationSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.ActivePylonstationSequenceSystem componentSystem, ProjectM.ActivePylonstationSequenceSystem/<>c__DisplayClass2_0& displayClass)
		this.prefabMap = constant1
		ProjectM.ActivePylonstationSequenceSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this


