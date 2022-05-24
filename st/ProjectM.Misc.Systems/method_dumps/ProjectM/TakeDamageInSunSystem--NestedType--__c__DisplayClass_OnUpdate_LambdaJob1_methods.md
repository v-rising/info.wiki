Type: <>c__DisplayClass_OnUpdate_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.TakeDamageInSunSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.TakeDamageInSun& takeDamage, ProjectM.TakeDamageInSunDebuffState& debuffState, Unity.Transforms.Translation& translation, Unity.Transforms.Rotation& rotation)
		ProjectM.ModifiableBool immuneToSun = takeDamage.ImmuneToSun
		ulong local7 = 0
		ulong local8 = 0

		System.Boolean boolean = ProjectM.ModifiableBool.op_Implicit(immuneToSun) //(ModifiableBool e)

		if (boolean != False)
		    takeDamage.ChargeValue = local8
		endif
        

		if (takeDamage.SunDamageDisabled == local8)
            goto INSN_180AB54AF
        endif
		takeDamage.ChargeValue = local8

		INSN_180AB54AF:
		ProjectM.TakeDamageInSunSystem <>4__this = this.<>4__this

		Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		System.Boolean boolean2 = <>4__this.HasComponent<ProjectM.Dead>(entity) //(Entity entity)

		System.Boolean isEmpty = .IsEmpty

		if (local8 != 0)
            goto INSN_180AB56C5
        endif
		ulong local19 = 0

		if (isEmpty != False)
            goto INSN_180AB55CC
        endif
		System.Single chargeValue = takeDamage.ChargeValue
		ProjectM.TakeDamageInSunSystem <>4__this2 = this.<>4__this

		if (chargeValue > local19)
            goto INSN_180AB5560
        endif

		Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager

		ProjectM.Shared.DestroyUtility.Destroy()
		ulong local27 = 0
		takeDamage.ChargeUpSequenceState = local27

		INSN_180AB5560:
		ProjectM.SequenceState chargeUpSequenceState = takeDamage.ChargeUpSequenceState

		Unity.Entities.EntityManager entityManager3 = entityManager2.EntityManager

		Unity.Collections.FixedString64 fixedString64 = Unity.Collections.FixedString64.op_Implicit()
		  = fixedString64.

		ProjectM.SequenceStateExtensions.SetBlackboardInput<System.Single>()

		INSN_180AB55CC:

		System.Boolean isEmpty2 = .IsEmpty

		if (isEmpty2 != False)
            goto INSN_180AB5608
        endif
		ProjectM.TakeDamageInSunSystem <>4__this3 = this.<>4__this

		Unity.Entities.EntityManager entityManager4 = <>4__this3.EntityManager

		ProjectM.Shared.DestroyUtility.Destroy()
		ulong local46 = 0
		takeDamage.ChargeUpSunbeamSequenceState = local46

		INSN_180AB5608:
		System.Single cooldownValue = takeDamage.CooldownValue

		if (cooldownValue <= local19)
            goto INSN_180AB5AD2
        endif
		System.Single chargeValue2 = takeDamage.ChargeValue

		System.Boolean isEmpty3 = .IsEmpty

		if (isEmpty3 == False)
            goto INSN_180AB5B81
        endif

		[instruction error - managed method being called is null]

		Unity.Entities.Entity item = .Item
		ProjectM.TakeDamageInSunSystem <>4__this4 = this.<>4__this

		Unity.Entities.EntityManager entityManager5 = <>4__this4.EntityManager
		  = <>4__this4.

		ProjectM.SequenceState sequenceState = ProjectM.SequenceUtility.PlaySequence()
		takeDamage.CooldownSequenceState = sequenceState

		INSN_180AB56C5:

		if (sequenceState == 0)
            goto INSN_180AB5755
        endif

		[instruction error - managed method being called is null]
		Unity.Entities.Entity local58 = sequenceState.Id

		Unity.Entities.Entity item2 = .Item
		ProjectM.TakeDamageInSunSystem <>4__this5 = this.<>4__this

		Unity.Entities.EntityManager entityManager6 = <>4__this5.EntityManager
		  = <>4__this5.

		ProjectM.SequenceState sequenceState2 = ProjectM.SequenceUtility.PlaySequence()
		takeDamage.ChargeUpSequenceState = sequenceState2

		INSN_180AB5755:

		System.Boolean isEmpty4 = .IsEmpty

		if (isEmpty4 == False)
            goto INSN_180AB57E2
        endif

		[instruction error - managed method being called is null]

		Unity.Entities.Entity item3 = .Item
		ProjectM.TakeDamageInSunSystem <>4__this6 = this.<>4__this

		Unity.Entities.EntityManager entityManager7 = <>4__this6.EntityManager
		  = <>4__this6.

		ProjectM.SequenceState sequenceState3 = ProjectM.SequenceUtility.PlaySequence()
		takeDamage.ChargeUpSunbeamSequenceState = sequenceState3

		INSN_180AB57E2:

		System.Boolean isEmpty5 = .IsEmpty

		if (isEmpty5 != False)
            goto INSN_180AB595A
        endif
		ProjectM.TakeDamageInSunSystem <>4__this7 = this.<>4__this
		ProjectM.SequenceState chargeUpSequenceState2 = takeDamage.ChargeUpSequenceState

		Unity.Entities.EntityManager entityManager8 = <>4__this7.EntityManager

		Unity.Collections.FixedString64 fixedString642 = Unity.Collections.FixedString64.op_Implicit()
		  = fixedString642.

		ProjectM.SequenceStateExtensions.SetBlackboardInput<System.Single>()
		ProjectM.TakeDamageInSunSystem <>4__this8 = this.<>4__this
		ProjectM.SequenceState chargeUpSequenceState3 = takeDamage.ChargeUpSequenceState

		Unity.Entities.EntityManager entityManager9 = <>4__this8.EntityManager

		Unity.Collections.FixedString64 fixedString643 = Unity.Collections.FixedString64.op_Implicit()
		  = fixedString643.
		System.Single single = this.sunDirection.z

		ProjectM.SequenceStateExtensions.SetBlackboardInput<Unity.Mathematics.float3>()
		ProjectM.TakeDamageInSunSystem <>4__this9 = this.<>4__this
		ProjectM.SequenceState chargeUpSequenceState4 = takeDamage.ChargeUpSequenceState

		Unity.Entities.EntityManager entityManager10 = <>4__this9.EntityManager

		Unity.Collections.FixedString64 fixedString644 = Unity.Collections.FixedString64.op_Implicit()
		  = fixedString644.

		ProjectM.SequenceStateExtensions.SetBlackboardInput<Unity.Entities.Entity>()

		INSN_180AB595A:

		System.Boolean isEmpty6 = .IsEmpty

		if (isEmpty6 != False)
            goto INSN_180AB5AD2
        endif
		ProjectM.TakeDamageInSunSystem <>4__this10 = this.<>4__this
		ProjectM.SequenceState chargeUpSunbeamSequenceState = takeDamage.ChargeUpSunbeamSequenceState

		Unity.Entities.EntityManager entityManager11 = <>4__this10.EntityManager

		Unity.Collections.FixedString64 fixedString645 = Unity.Collections.FixedString64.op_Implicit()
		  = fixedString645.

		ProjectM.SequenceStateExtensions.SetBlackboardInput<System.Single>()
		ProjectM.TakeDamageInSunSystem <>4__this11 = this.<>4__this
		ProjectM.SequenceState chargeUpSunbeamSequenceState2 = takeDamage.ChargeUpSunbeamSequenceState

		Unity.Entities.EntityManager entityManager12 = <>4__this11.EntityManager

		Unity.Collections.FixedString64 fixedString646 = Unity.Collections.FixedString64.op_Implicit()
		  = fixedString646.
		System.Single single2 = this.sunDirection.z

		ProjectM.SequenceStateExtensions.SetBlackboardInput<Unity.Mathematics.float3>()
		ProjectM.TakeDamageInSunSystem <>4__this12 = this.<>4__this
		ProjectM.SequenceState chargeUpSunbeamSequenceState3 = takeDamage.ChargeUpSunbeamSequenceState

		Unity.Entities.EntityManager entityManager13 = <>4__this12.EntityManager

		Unity.Collections.FixedString64 fixedString647 = Unity.Collections.FixedString64.op_Implicit()
		  = fixedString647.

		ProjectM.SequenceStateExtensions.SetBlackboardInput<Unity.Entities.Entity>()

		INSN_180AB5AD2:

		System.Boolean isEmpty7 = .IsEmpty

		if (isEmpty7 != False)
            goto INSN_180AB5B81
        endif
		ProjectM.TakeDamageInSunSystem <>4__this13 = this.<>4__this

		Unity.Entities.EntityManager entityManager14 = <>4__this13.EntityManager

		ProjectM.Shared.DestroyUtility.Destroy()
		ulong local148 = 0
		takeDamage.CooldownSequenceState = local148
		ProjectM.TakeDamageInSunSystem <>4__this14 = this.<>4__this

		Unity.Entities.EntityManager entityManager15 = <>4__this14.EntityManager

		Unity.Collections.FixedString64 fixedString648 = Unity.Collections.FixedString64.op_Implicit()
		  = fixedString648.

		ProjectM.SequenceStateExtensions.SetBlackboardInput<System.Single>()

		INSN_180AB5B81:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TakeDamageInSunSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ReadFromDisplayClass(ProjectM.TakeDamageInSunSystem/<>c__DisplayClass8_0& displayClass)
		System.Boolean sunDamageDisabled = displayClass.sunDamageDisabled
		this.sunDamageDisabled = sunDamageDisabled
		ProjectM.TakeDamageInSunSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookup = displayClass.prefabLookup
		this.prefabLookup = prefabLookup
		System.Single single = displayClass.sunDirection.z
		this.sunDirection.z = single
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TakeDamageInSunSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void WriteToDisplayClass(ProjectM.TakeDamageInSunSystem/<>c__DisplayClass8_0& displayClass)
		displayClass.sunDamageDisabled = constant1
		ProjectM.TakeDamageInSunSystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookup = this.prefabLookup
		displayClass.prefabLookup = prefabLookup
		System.Single single = this.sunDirection.z
		displayClass.sunDirection.z = single
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TakeDamageInSunSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.TakeDamageInSunSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.TakeDamageInSunSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		System.Int32 96 = 96
		System.Int32 96 = 96
		ulong local5 = 0

		ProjectM.TakeDamageInSunSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.TakeDamageInSunSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		T t = .For()
		  = .
		  = .
		  = .
		  = .
		  = .

		ProjectM.TakeDamageInSunDebuffState takeDamageInSunDebuffState = .For()

		T t2 = .For()
		  = .

		T t3 = .For()

		ProjectM.TakeDamageInSunSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1 <>c__DisplayClass_OnUpdate_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.TakeDamageInSunSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_OnUpdate_LambdaJob1.OriginalLambdaBody()

		.WriteBack()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TakeDamageInSunSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		ulong local4 = 0

		ProjectM.TakeDamageInSunSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		System.Int32 _typeIndex = runtimes.runtime_takeDamage._typeIndex
		System.Int32 _typeIndex2 = runtimes.runtime_debuffState._typeIndex
		System.Int32 _typeIndex3 = runtimes.runtime_translation._typeIndex
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.TakeDamageInSunSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TakeDamageInSunSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.TakeDamageInSunSystem componentSystem, ProjectM.TakeDamageInSunSystem/<>c__DisplayClass8_0& displayClass)
		System.Boolean sunDamageDisabled = displayClass.sunDamageDisabled
		this.sunDamageDisabled = sunDamageDisabled
		ProjectM.TakeDamageInSunSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookup = displayClass.prefabLookup
		this.prefabLookup = prefabLookup
		System.Single single = displayClass.sunDirection.z
		this.sunDirection.z = single
		return


