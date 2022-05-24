Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AbilityBarParentBinderSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.DynamicBuffer`1<ProjectM.AbilityGroupSlotBuffer>& abilitySlots, ProjectM.AbilityBar_Shared& abilityBar_Shared, ProjectM.AbilityBar_Client& abilityBar)
		ulong local4 = 0
		ulong local6 = 0

		if (abilityBar.IsSimulating != local6)
		endif
        

		System.Int32 length = abilitySlots.Length

		if (length <= 0)
            goto INSN_181A57123
        endif

		T item = abilitySlots.Item
		  = .

		if (item == 0)
            goto INSN_181A570D6
        endif

		T item2 = abilitySlots.Item
		  = .

		System.Boolean isSlotEntityInitialized = .IsSlotEntityInitialized

		if (isSlotEntityInitialized == False)
            goto INSN_181A570D6
        endif

		T item3 = .Item
		  = .

		System.Boolean boolean = .TryGetSyncedEntity(local6) //(Entity& entity)

		if (boolean == False)
            goto INSN_181A570D6
        endif

		System.Boolean boolean2 = this.HasComponent<ProjectM.AbilityGroupSlot>(local6) //(Entity entity)

		if (boolean2 == False)
            goto INSN_181A570D6
        endif

		ProjectM.AbilityGroupSlot componentData = this.GetComponentData<ProjectM.AbilityGroupSlot>()
		ulong local40 = 0

		[instruction error - managed method being called is null]
		ProjectM.NetworkedEntity local44 = componentData.AbilityBar

		[instruction error - managed method being called is null]

		if (componentData != 0)
            goto INSN_181A570D6
        endif

		System.Boolean boolean3 = local40.TryGetSyncedEntity()

		if (boolean3 == False)
            goto INSN_181A570D6
        endif
		ulong local47 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (boolean3 != False)
            goto INSN_181A570D6
        endif
		System.Int32 inputCount = this.inputCount

		System.Boolean boolean4 = this.HasComponent<ProjectM.AbilityCooldownState>()

		if (boolean4 == False)
            goto INSN_181A56CD9
        endif

		ProjectM.AbilityCooldownState componentData2 = this.GetComponentData<ProjectM.AbilityCooldownState>()

		ProjectM.AbilityCooldownState componentData3 = this.GetComponentData<ProjectM.AbilityCooldownData>()

		System.Single currentCooldown = this.GetCurrentCooldown()

		INSN_181A56CD9:

		System.Boolean boolean5 = this.HasComponent<ProjectM.AbilityGroupStartAbilitiesBuffer>()

		if (boolean5 == False)
            goto INSN_181A56D9A
        endif

		Unity.Entities.DynamicBuffer`1<ProjectM.AbilityGroupStartAbilitiesBuffer> buffer = this.GetBuffer<ProjectM.AbilityGroupStartAbilitiesBuffer>()

		System.Int32 length2 = this.Length

		if (length2 <= 0)
            goto INSN_181A56D9A
        endif
		ulong local60 = 0

		ProjectM.AbilityGroupStartAbilitiesBuffer item4 = this.Item
		ProjectM.PrefabGUID local62 = item4.PrefabGUID

		Unity.Entities.Entity item5 = .Item

		System.Boolean boolean6 = this.HasComponent<ProjectM.EnergyRequirement>(item5) //(Entity entity)

		if (boolean6 == False)
            goto INSN_181A56D9A
        endif

		ProjectM.EnergyRequirement componentData4 = this.GetComponentData<ProjectM.EnergyRequirement>(item5) //(Entity entity)

		..ctor(item5) //(T value)

		INSN_181A56D9A:

		Unity.Entities.DynamicBuffer`1<ProjectM.AbilityStateBuffer> buffer2 = .GetBuffer<ProjectM.AbilityStateBuffer>()
		ulong local68 = 0

		System.Int32 length3 = .Length

		if (length3 <= 0)
            goto INSN_181A56EDD
        endif
		System.Int32 1 = 1

		T item6 = .Item
		  = .

		System.Boolean boolean7 = .TryGetSyncedEntity(local6) //(Entity& entity)

		if (boolean7 == False)
            goto INSN_181A56EBC
        endif

		System.Boolean boolean8 = this.HasComponent<ProjectM.AbilityCooldownState>(local6) //(Entity entity)

		if (boolean8 == False)
            goto INSN_181A56E9E
        endif

		ProjectM.AbilityCooldownState componentData5 = this.GetComponentData<ProjectM.AbilityCooldownState>()

		ProjectM.AbilityCooldownData componentData6 = this.GetComponentData<ProjectM.AbilityCooldownData>()

		System.Single currentCooldown2 = this.GetCurrentCooldown()

		if (currentCooldown2 <= currentCooldown)
            goto INSN_181A56E9E
        endif
		currentCooldown = currentCooldown2

		INSN_181A56E9E:

		System.Boolean boolean9 = this.HasComponent<ProjectM.AbilityHoldToCastData>(local6) //(Entity entity)

		INSN_181A56EBC:
		local68 += 1

		System.Int32 length4 = this.Length

		INSN_181A56EDD:
		ulong local81 = 0

		System.Boolean boolean10 = this.HasComponent<ProjectM.AbilityChargesState>()

		if (boolean10 == False)
            goto INSN_181A56FA9
        endif

		ProjectM.AbilityChargesState componentData7 = this.GetComponentData<ProjectM.AbilityChargesState>()

		ProjectM.AbilityChargesState componentData8 = this.GetComponentData<ProjectM.AbilityChargesState>()
		  = componentData8.

		if (componentData7 <= 0)
            goto INSN_181A56F65
        endif
		System.Int32 local85 = componentData7.CurrentCharges

		..ctor(local85) //(T value)

		INSN_181A56F65:

		System.Single currentChargeTime = .GetCurrentChargeTime()
		currentCooldown = currentChargeTime

		[instruction error - managed method being called is null]
		  = currentChargeTime * .

		INSN_181A56FA9:

		Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()

		Unity.Entities.Entity syncedEntityOrNull2 = .GetSyncedEntityOrNull()

		[instruction error - managed method being called is null]

		if (syncedEntityOrNull2 == 0)
            goto INSN_181A57034
        endif

		if (syncedEntityOrNull2 == 0)
            goto INSN_181A57034
        endif

		if ( != 0)
            goto INSN_181A57034
        endif

		if (1 == 0)
            goto INSN_181A5703B
        endif

		[instruction error - managed method being called is null]

		..ctor(syncedEntityOrNull2) //(T value)

		INSN_181A57034:

		INSN_181A5703B:

		if (constant103 == local81)
            goto INSN_181A5706F
        endif

		..ctor(syncedEntityOrNull2) //(T value)

		INSN_181A5706F:

		System.Single single = Unity.Mathematics.math.max(local81, 1) //(Single x, Single y)

		Unity.Entities.Entity item7 = .Item

		.Add()

		INSN_181A570D6:
		local6 += 1

		System.Int32 length5 = .Length

		INSN_181A57123:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AbilityBarParentBinderSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.UI.AbilityBarParentBinderSystem/<>c__DisplayClass9_0& displayClass)
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = displayClass.prefabLookupMap
		this.entityManager = constant1
		System.Int32 inputCount = displayClass.inputCount
		this.prefabLookupMap = prefabLookupMap
		this.inputCount = inputCount
		Unity.Collections.NativeList`1<ProjectM.UI.AbilityBarParentBinderSystem/SlotData> targetSlotEntities = displayClass.targetSlotEntities
		System.Double serverTime = displayClass.serverTime
		this.serverTime = serverTime
		this.targetSlotEntities = targetSlotEntities
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AbilityBarParentBinderSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.UI.AbilityBarParentBinderSystem/<>c__DisplayClass9_0& displayClass)
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = this.prefabLookupMap
		displayClass.entityManager = constant1
		System.Int32 inputCount = this.inputCount
		displayClass.prefabLookupMap = prefabLookupMap
		displayClass.inputCount = inputCount
		Unity.Collections.NativeList`1<ProjectM.UI.AbilityBarParentBinderSystem/SlotData> targetSlotEntities = this.targetSlotEntities
		System.Double serverTime = this.serverTime
		displayClass.serverTime = serverTime
		displayClass.targetSlotEntities = targetSlotEntities
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AbilityBarParentBinderSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.UI.AbilityBarParentBinderSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AbilityBarParentBinderSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UI.AbilityBarParentBinderSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)
		ulong local3 = 0

		System.Int32 count = chunk.Count
		ulong local6 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    ProjectM.AbilityBar_Shared abilityBar_Shared = .For(local6) //(Int32 i)

		    ProjectM.AbilityBar_Client abilityBar_Client = .For(local6) //(Int32 i)
		    local6 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AbilityBarParentBinderSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.UI.AbilityBarParentBinderSystem componentSystem, ProjectM.UI.AbilityBarParentBinderSystem/<>c__DisplayClass9_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(AbilityBarParentBinderSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass9_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AbilityBarParentBinderSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.AbilityBarParentBinderSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.UI.RunWithoutJobSystem_000001BC$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AbilityBarParentBinderSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.AbilityBarParentBinderSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.AbilityBarParentBinderSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UI.AbilityBarParentBinderSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


