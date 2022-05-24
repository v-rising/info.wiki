Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.ValidateAbilityGroupsSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.AbilityGroupSlot& groupSlot)
		Unity.Entities.Entity _Entity = groupSlot.StateEntity._Entity
		ulong local3 = 0
		ulong local4 = 0
		ulong local5 = 0

		[instruction error - managed method being called is null]

		System.Boolean boolean = Unity.Entities.Entity.op_Inequality(_Entity, local3) //(Entity lhs, Entity rhs)

		if (boolean != False)
		    System.Int32 version = groupSlot.StateEntity._Entity.Version
		    groupSlot.PreviousStateEntity._Entity.Version = version
		endif
        
		System.UInt16 _Identifier = groupSlot.GroupGuid._Identifier

		[instruction error - managed method being called is null]
		ulong local11 = 0

		System.Int64 workingSet = System.Environment.WorkingSet

		[instruction error - managed method being called is null]

		if (workingSet != constant24)
            goto INSN_181A23142
        endif
		  = groupSlot.
		ProjectM.PrefabGUID _Value = groupSlot.GroupGuid._Value

		if ( <= local4)
            goto INSN_181A22863
        endif
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		[instruction error - managed method being called is null]

		if (workingSet == constant26)
            goto INSN_181A227FE
        endif

		[instruction error - managed method being called is null]

		if (workingSet != constant28)
            goto INSN_181A2280D
        endif

		INSN_181A227FE:
		local4 += 1
		local4 += 20

		INSN_181A2280D:
		System.Int32 slotId = groupSlot.SlotId
		ProjectM.Gameplay.ValidateAbilityGroupsSystem <>4__this = this.<>4__this

		Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		<>4__this.SetComponentData<ProjectM.AbilityGroupState>()

		INSN_181A22863:

		[instruction error - managed method being called is null]

		if (entityManager == 0)
            goto INSN_181A2292A
        endif
		System.Int32 local24 = _Value.GuidHash

		System.Boolean boolean2 = .ContainsKey(local24) //(TKey key)

		if (boolean2 != False)
            goto INSN_181A228E2
        endif

		System.String string = System.String.Format("Ability: {0} doesn't exists.", boolean2) //(String format, Object arg0)

		UnityEngine.Debug.LogError(string) //(Object message)

		INSN_181A228E2:
		ProjectM.Gameplay.ValidateAbilityGroupsSystem <>4__this2 = this.<>4__this

		Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager
		System.Int32 slotId2 = groupSlot.SlotId
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = this.prefabLookupMap
		System.Int32 local34 = _Value.GuidHash

		ProjectM.AbilityUtilitiesServer.InstantiateAbilityGroup()

		INSN_181A2292A:

		[instruction error - managed method being called is null]
		ProjectM.ModifiableBool copyCooldown = groupSlot.CopyCooldown
		ulong local39 = 0
		ulong local40 = 0
		  = entityManager2.
		groupSlot.StateEntity._Entity.Version = entityManager2

		System.Boolean boolean3 = ProjectM.ModifiableBool.op_Implicit(copyCooldown) //(ModifiableBool e)

		if (boolean3 == False)
            goto INSN_181A2310B
        endif
		ProjectM.Gameplay.ValidateAbilityGroupsSystem <>4__this3 = this.<>4__this
		Unity.Entities.Entity _Entity2 = groupSlot.PreviousStateEntity._Entity

		Unity.Entities.EntityManager entityManager3 = <>4__this3.EntityManager

		System.Boolean boolean4 = <>4__this3.HasComponent<ProjectM.AbilityChargesState>(_Entity2) //(Entity entity)

		if (boolean4 == False)
            goto INSN_181A22AA8
        endif
		ProjectM.Gameplay.ValidateAbilityGroupsSystem <>4__this4 = this.<>4__this

		Unity.Entities.EntityManager entityManager4 = <>4__this4.EntityManager

		System.Boolean boolean5 = <>4__this4.HasComponent<ProjectM.AbilityChargesData>(_Entity2) //(Entity entity)

		if (boolean5 == False)
            goto INSN_181A22AA8
        endif
		ProjectM.Gameplay.ValidateAbilityGroupsSystem <>4__this5 = this.<>4__this

		Unity.Entities.EntityManager entityManager5 = <>4__this5.EntityManager

		ProjectM.AbilityChargesState componentData = <>4__this5.GetComponentData<ProjectM.AbilityChargesState>(_Entity2) //(Entity entity)
		ProjectM.Gameplay.ValidateAbilityGroupsSystem <>4__this6 = this.<>4__this
		ulong local56 = 0

		Unity.Entities.EntityManager entityManager6 = <>4__this6.EntityManager

		ProjectM.AbilityChargesData componentData2 = <>4__this6.GetComponentData<ProjectM.AbilityChargesData>(local56) //(Entity entity)
		System.Single chargeUpTime = componentData2.ChargeUpTime

		System.Single currentChargeTime = <>4__this6.GetCurrentChargeTime()
		  =  * .

		if ( <= local39)
            goto INSN_181A22AA8
        endif

		INSN_181A22AA8:
		ProjectM.Gameplay.ValidateAbilityGroupsSystem <>4__this7 = this.<>4__this

		Unity.Entities.EntityManager entityManager7 = <>4__this7.EntityManager

		System.Boolean boolean6 = <>4__this7.HasComponent<ProjectM.AbilityCooldownState>(_Entity2) //(Entity entity)

		if (boolean6 == False)
            goto INSN_181A22B34
        endif
		ProjectM.Gameplay.ValidateAbilityGroupsSystem <>4__this8 = this.<>4__this
		ulong local67 = 0

		Unity.Entities.EntityManager entityManager8 = <>4__this8.EntityManager

		ProjectM.AbilityCooldownState componentData3 = .GetComponentData<ProjectM.AbilityCooldownState>(local67) //(Entity entity)

		System.Single currentCooldown = .GetCurrentCooldown(local67) //(Double serverTime)

		if (currentCooldown <= local40)
            goto INSN_181A22B34
        endif

		INSN_181A22B34:
		ProjectM.Gameplay.ValidateAbilityGroupsSystem <>4__this9 = this.<>4__this

		Unity.Entities.EntityManager entityManager9 = <>4__this9.EntityManager

		System.Boolean boolean7 = <>4__this9.HasComponent<ProjectM.AbilityStateBuffer>(_Entity2) //(Entity entity)

		if (boolean7 == False)
            goto INSN_181A22CB6
        endif
		ProjectM.Gameplay.ValidateAbilityGroupsSystem <>4__this10 = this.<>4__this
		ulong local77 = 0

		Unity.Entities.EntityManager entityManager10 = <>4__this10.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.AbilityStateBuffer> buffer = .GetBuffer<ProjectM.AbilityStateBuffer>(local77) //(Entity entity)

		System.Int32 length = .Length

		if (length <= 0)
            goto INSN_181A22CB6
        endif

		T item = .Item
		  = .

		System.Boolean boolean8 = .TryGetSyncedEntity()

		if (boolean8 == False)
            goto INSN_181A22C9C
        endif
		ProjectM.Gameplay.ValidateAbilityGroupsSystem <>4__this11 = this.<>4__this
		ulong local85 = 0

		Unity.Entities.EntityManager entityManager11 = <>4__this11.EntityManager

		System.Boolean boolean9 = <>4__this11.HasComponent<ProjectM.AbilityCooldownState>(local85) //(Entity entity)

		if (boolean9 == False)
            goto INSN_181A22C9C
        endif
		ProjectM.Gameplay.ValidateAbilityGroupsSystem <>4__this12 = this.<>4__this
		ulong local89 = 0

		Unity.Entities.EntityManager entityManager12 = <>4__this12.EntityManager

		ProjectM.AbilityCooldownState componentData4 = .GetComponentData<ProjectM.AbilityCooldownState>(local89) //(Entity entity)

		System.Single currentCooldown2 = .GetCurrentCooldown(local89) //(Double serverTime)

		if (currentCooldown2 <= currentCooldown)
            goto INSN_181A22C9C
        endif
		currentCooldown = currentCooldown2

		INSN_181A22C9C:
		local4 += 1

		System.Int32 length2 = .Length

		INSN_181A22CB6:

		if (currentCooldown <= local39)
            goto INSN_181A2310B
        endif
		ProjectM.Gameplay.ValidateAbilityGroupsSystem <>4__this13 = this.<>4__this

		Unity.Entities.EntityManager entityManager13 = <>4__this13.EntityManager

		System.Boolean boolean10 = <>4__this13.HasComponent<ProjectM.AbilityChargesState>(local4) //(Entity entity)

		if (boolean10 == False)
            goto INSN_181A22E77
        endif
		ProjectM.Gameplay.ValidateAbilityGroupsSystem <>4__this14 = this.<>4__this

		Unity.Entities.EntityManager entityManager14 = <>4__this14.EntityManager

		System.Boolean boolean11 = <>4__this14.HasComponent<ProjectM.AbilityChargesData>(local4) //(Entity entity)

		if (boolean11 == False)
            goto INSN_181A22E77
        endif
		ProjectM.Gameplay.ValidateAbilityGroupsSystem <>4__this15 = this.<>4__this

		Unity.Entities.EntityManager entityManager15 = <>4__this15.EntityManager

		ProjectM.AbilityChargesState componentData5 = <>4__this15.GetComponentData<ProjectM.AbilityChargesState>(local4) //(Entity entity)
		ProjectM.Gameplay.ValidateAbilityGroupsSystem <>4__this16 = this.<>4__this
		ulong local108 = 0

		Unity.Entities.EntityManager entityManager16 = <>4__this16.EntityManager

		ProjectM.AbilityChargesData componentData6 = .GetComponentData<ProjectM.AbilityChargesData>(local108) //(Entity entity)
		System.Single chargeUpTime2 = componentData6.ChargeUpTime
		ulong local113 = 0
		 -= local108
		ProjectM.Gameplay.ValidateAbilityGroupsSystem <>4__this17 = this.<>4__this
		System.Int32 -1 = 4294967295
		  = local113 * .

		Unity.Entities.EntityManager entityManager17 = <>4__this17.EntityManager

		<>4__this17.SetComponentData<ProjectM.AbilityChargesState>(local4, local4) //(Entity entity, T componentData)

		INSN_181A22E77:
		ProjectM.Gameplay.ValidateAbilityGroupsSystem <>4__this18 = this.<>4__this

		Unity.Entities.EntityManager entityManager18 = <>4__this18.EntityManager

		System.Boolean boolean12 = <>4__this18.HasComponent<ProjectM.AbilityCooldownState>(local4) //(Entity entity)

		if (boolean12 == False)
            goto INSN_181A22F4F
        endif
		ProjectM.Gameplay.ValidateAbilityGroupsSystem <>4__this19 = this.<>4__this
		ulong local122 = 0

		Unity.Entities.EntityManager entityManager19 = <>4__this19.EntityManager

		ProjectM.AbilityCooldownState componentData7 = <>4__this19.GetComponentData<ProjectM.AbilityCooldownState>(local122) //(Entity entity)
		ProjectM.Gameplay.ValidateAbilityGroupsSystem <>4__this20 = this.<>4__this

		Unity.Entities.EntityManager entityManager20 = <>4__this20.EntityManager

		<>4__this20.SetComponentData<ProjectM.AbilityCooldownState>()

		INSN_181A22F4F:
		ProjectM.Gameplay.ValidateAbilityGroupsSystem <>4__this21 = this.<>4__this

		Unity.Entities.EntityManager entityManager21 = <>4__this21.EntityManager

		System.Boolean boolean13 = <>4__this21.HasComponent<ProjectM.AbilityStateBuffer>(local4) //(Entity entity)

		if (boolean13 == False)
            goto INSN_181A2310B
        endif
		ProjectM.Gameplay.ValidateAbilityGroupsSystem <>4__this22 = this.<>4__this
		ulong local136 = 0

		Unity.Entities.EntityManager entityManager22 = <>4__this22.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.AbilityStateBuffer> buffer2 = .GetBuffer<ProjectM.AbilityStateBuffer>(local136) //(Entity entity)

		System.Int32 length3 = .Length

		if (length3 <= 0)
            goto INSN_181A2310B
        endif

		T item2 = .Item
		  = .

		System.Boolean boolean14 = .TryGetSyncedEntity()

		if (boolean14 == False)
            goto INSN_181A230F1
        endif
		ProjectM.Gameplay.ValidateAbilityGroupsSystem <>4__this23 = this.<>4__this
		ulong local144 = 0

		Unity.Entities.EntityManager entityManager23 = <>4__this23.EntityManager

		System.Boolean boolean15 = <>4__this23.HasComponent<ProjectM.AbilityCooldownState>(local144) //(Entity entity)

		if (boolean15 == False)
            goto INSN_181A230F1
        endif
		ProjectM.Gameplay.ValidateAbilityGroupsSystem <>4__this24 = this.<>4__this
		ulong local148 = 0

		Unity.Entities.EntityManager entityManager24 = <>4__this24.EntityManager

		ProjectM.AbilityCooldownState componentData8 = .GetComponentData<ProjectM.AbilityCooldownState>(local148) //(Entity entity)
		ulong local152 = 0
		ProjectM.Gameplay.ValidateAbilityGroupsSystem <>4__this25 = this.<>4__this
		ulong local154 = 0

		Unity.Entities.EntityManager entityManager25 = <>4__this25.EntityManager

		<>4__this25.SetComponentData<ProjectM.AbilityCooldownState>(local154, local152) //(Entity entity, T componentData)

		INSN_181A230F1:
		local4 += 1

		System.Int32 length4 = <>4__this25.Length

		INSN_181A2310B:
		return

		INSN_181A23142:
		ulong local157 = 0
		groupSlot.StateEntity = local157
		groupSlot.StateEntity._Entity.Version = local157
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.ValidateAbilityGroupsSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.ValidateAbilityGroupsSystem/<>c__DisplayClass3_0& displayClass)
		this.groupStates = constant1
		Unity.Collections.NativeArray`1<Unity.Entities.Entity> entities = displayClass.entities
		this.entities = entities
		ProjectM.Gameplay.ValidateAbilityGroupsSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = displayClass.prefabLookupMap
		this.prefabLookupMap = prefabLookupMap
		System.Double serverTime = displayClass.serverTime
		this.serverTime = serverTime
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.ValidateAbilityGroupsSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Gameplay.ValidateAbilityGroupsSystem/<>c__DisplayClass3_0& displayClass)
		displayClass.groupStates = constant1
		Unity.Collections.NativeArray`1<Unity.Entities.Entity> entities = this.entities
		displayClass.entities = entities
		ProjectM.Gameplay.ValidateAbilityGroupsSystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = this.prefabLookupMap
		displayClass.prefabLookupMap = prefabLookupMap
		System.Double serverTime = this.serverTime
		displayClass.serverTime = serverTime
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.ValidateAbilityGroupsSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Gameplay.ValidateAbilityGroupsSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.ValidateAbilityGroupsSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.Gameplay.ValidateAbilityGroupsSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.ValidateAbilityGroupsSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		T t = .For()
		  = .
		  = .

		ProjectM.Gameplay.ValidateAbilityGroupsSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.ValidateAbilityGroupsSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_OnUpdate_LambdaJob0.OriginalLambdaBody()

		.WriteBack()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.ValidateAbilityGroupsSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 80 = 80
		ulong local4 = 0

		ProjectM.Gameplay.ValidateAbilityGroupsSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/StructuralChangeRuntime<ProjectM.AbilityGroupSlot> runtime_groupSlot = runtimes.runtime_groupSlot
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.Gameplay.ValidateAbilityGroupsSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.ValidateAbilityGroupsSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.ValidateAbilityGroupsSystem componentSystem, ProjectM.Gameplay.ValidateAbilityGroupsSystem/<>c__DisplayClass3_0& displayClass)
		this.groupStates = constant1
		Unity.Collections.NativeArray`1<Unity.Entities.Entity> entities = displayClass.entities
		this.entities = entities
		ProjectM.Gameplay.ValidateAbilityGroupsSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = displayClass.prefabLookupMap
		this.prefabLookupMap = prefabLookupMap
		System.Double serverTime = displayClass.serverTime
		this.serverTime = serverTime
		return


