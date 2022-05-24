Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.PlayMountedSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.PlayMountedSequence& sequences, Unity.Transforms.Rotation& rotation, ProjectM.LifeTime& lifeTime, ProjectM.EntityOwner& entityOwner)
		ulong local6 = 0
		ulong local7 = 0

		System.Boolean isEmpty = .IsEmpty

		if (isEmpty != False)

		    [instruction error - managed method being called is null]

		    System.Boolean boolean = this.TryGetValue()

		    if (boolean != False)
		        ProjectM.PlayMountedSequenceSystem <>4__this = this.<>4__this
		        ulong local13 = 0

		        Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		        System.Boolean boolean2 = .HasComponent<ProjectM.Mounter>(local13) //(Entity entity)

		        if (boolean2 != False)
                    goto INSN_1820343D3
                endif
		        ulong local16 = 0

		        [instruction error - managed method being called is null]
		        ulong local17 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (boolean2 != False)

		            UnityEngine.Debug.LogError("Trying to create a Mounted Sequence but EntityOwner.Owner to be set in CharacterEntity slot does not exist!") //(Object message)
		        endif
                
		        ProjectM.PlayMountedSequenceSystem <>4__this2 = this.<>4__this

		        Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager
		        ProjectM.PlayMountedSequenceSystem <>4__this3 = this.<>4__this

		        Unity.Entities.EntityManager entityManager3 = <>4__this3.EntityManager

		        Unity.Transforms.Translation componentData = <>4__this3.GetComponentData<Unity.Transforms.Translation>()
		          = componentData.

		        ProjectM.SequenceState sequenceState = ProjectM.SequenceUtility.PlaySequence()
		        ProjectM.PlayMountedSequenceSystem <>4__this4 = this.<>4__this

		        Unity.Entities.EntityManager entityManager4 = <>4__this4.EntityManager

		        Unity.Collections.FixedString64 fixedString64 = Unity.Collections.FixedString64.op_Implicit()
		          = fixedString64.
		        System.Byte byte0014 = fixedString64.bytes.offset0016.byte0014
		        System.Byte byte00142 = fixedString64.bytes.offset0032.byte0014

		        ProjectM.SequenceStateExtensions.SetBlackboardInput<System.Single>()
		        ProjectM.PlayMountedSequenceSystem <>4__this5 = this.<>4__this

		        Unity.Entities.EntityManager entityManager5 = <>4__this5.EntityManager

		        Unity.Collections.FixedString64 fixedString642 = Unity.Collections.FixedString64.op_Implicit()
		          = fixedString642.
		        System.Byte byte00143 = fixedString642.bytes.offset0016.byte0014
		        System.Byte byte00144 = fixedString642.bytes.offset0032.byte0014

		        ProjectM.SequenceStateExtensions.SetBlackboardInput<Unity.Mathematics.quaternion>()
		        ProjectM.PlayMountedSequenceSystem <>4__this6 = this.<>4__this

		        Unity.Entities.EntityManager entityManager6 = <>4__this6.EntityManager

		        Unity.Collections.FixedString64 fixedString643 = Unity.Collections.FixedString64.op_Implicit()
		          = fixedString643.
		        System.Byte byte00145 = fixedString643.bytes.offset0016.byte0014
		        System.Byte byte00146 = fixedString643.bytes.offset0032.byte0014

		        ProjectM.SequenceStateExtensions.SetBlackboardInput<System.Boolean>()
		        ProjectM.PlayMountedSequenceSystem <>4__this7 = this.<>4__this

		        Unity.Entities.EntityManager entityManager7 = <>4__this7.EntityManager

		        Unity.Collections.FixedString64 fixedString644 = Unity.Collections.FixedString64.op_Implicit()
		          = fixedString644.
		        System.Byte byte00147 = fixedString644.bytes.offset0016.byte0014
		        System.Byte byte00148 = fixedString644.bytes.offset0032.byte0014

		        ProjectM.SequenceStateExtensions.SetBlackboardInput<Unity.Entities.Entity>()
		        ProjectM.PlayMountedSequenceSystem <>4__this8 = this.<>4__this

		        Unity.Entities.EntityManager entityManager8 = <>4__this8.EntityManager

		        Unity.Collections.FixedString64 fixedString645 = Unity.Collections.FixedString64.op_Implicit()
		          = fixedString645.
		        System.Byte byte00149 = fixedString645.bytes.offset0016.byte0014

		        ProjectM.SequenceStateExtensions.SetBlackboardInput<Unity.Entities.Entity>()
		    endif
            
		    return

		    INSN_1820343D3:
		    ProjectM.PlayMountedSequenceSystem <>4__this9 = this.<>4__this

		    Unity.Entities.EntityManager entityManager9 = <>4__this9.EntityManager

		    ProjectM.Mounter componentData2 = <>4__this9.GetComponentData<ProjectM.Mounter>()
		    ulong local78 = 0
		    System.UInt16 _Identifier = componentData2.GallopMaxSpeedMultiplier._Identifier

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (_Identifier != constant72)
		        ProjectM.PlayMountedSequenceSystem <>4__this10 = this.<>4__this

		        Unity.Entities.EntityManager entityManager10 = <>4__this10.EntityManager

		        ProjectM.Mounter componentData3 = <>4__this10.GetComponentData<ProjectM.Mounter>()
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayMountedSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.PlayMountedSequenceSystem/<>c__DisplayClass2_0& displayClass)
		this.prefabLookupMap = constant1
		ProjectM.PlayMountedSequenceSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayMountedSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.PlayMountedSequenceSystem/<>c__DisplayClass2_0& displayClass)
		displayClass.prefabLookupMap = constant1
		ProjectM.PlayMountedSequenceSystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayMountedSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.PlayMountedSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayMountedSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)

		ProjectM.PlayMountedSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.PlayMountedSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		T t = .For()
		  = .

		T t2 = .For()

		ProjectM.LifeTime lifeTime = .For()

		ProjectM.EntityOwner entityOwner = .For()

		ProjectM.PlayMountedSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.PlayMountedSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_OnUpdate_LambdaJob0.OriginalLambdaBody()

		.WriteBack()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayMountedSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		ulong local4 = 0

		ProjectM.PlayMountedSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		System.Int32 _typeIndex = runtimes.runtime_sequences._typeIndex
		System.Int32 _typeIndex2 = runtimes.runtime_rotation._typeIndex
		System.Int32 _typeIndex3 = runtimes.runtime_lifeTime._typeIndex
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.PlayMountedSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayMountedSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.PlayMountedSequenceSystem componentSystem, ProjectM.PlayMountedSequenceSystem/<>c__DisplayClass2_0& displayClass)
		this.prefabLookupMap = constant1
		ProjectM.PlayMountedSequenceSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this


