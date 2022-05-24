Type: <>c__DisplayClass_OnUpdate_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.EquipmentSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Equippable& equippable, ProjectM.EquippableData& equippableData, ProjectM.ItemData& itemData)
		ulong local6 = 0
		  = equippable.

		System.Boolean boolean = .HasComponent(local6) //(Entity entity)

		if (boolean == False)
		    ulong local10 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (boolean != False)
                goto INSN_18475D47A
            endif
		endif
        

		System.Boolean boolean2 = .HasComponent(local6) //(Entity entity)

		if (boolean2 == False)
            goto INSN_18475D491
        endif
		  = boolean2.
		  = boolean2.

		System.Boolean bloodBound = .BloodBound

		if (bloodBound != False)
            goto INSN_18475D491
        endif

		INSN_18475D47A:
		ulong local15 = 0
		equippable.EquipTarget = local15
		equippable. = local15
		return

		INSN_18475D491:

		System.Boolean boolean3 = this.HasComponent(entity) //(Entity entity)
		ulong local18 = 0

		if (boolean3 == False)
            goto INSN_18475D8EC
        endif

		T item = this.Item
		ulong local20 = 0
		  = .
		  = .
		  = .

		if ( != local18)
            goto INSN_18475D88B
        endif

		if (this.durabilityDisabled != local18)
            goto INSN_18475D88B
        endif

		System.Boolean boolean4 = .HasComponent()

		if (boolean4 == False)
            goto INSN_18475D844
        endif

		ProjectM.Equipment item2 = .Item
		EntityCommandBufferSafe spawnCommandBuffer = this.spawnCommandBuffer
		  = item2.
		Unity.Entities.EntityManager entityManager = this.entityManager

		Unity.Entities.Entity entity = ProjectM.ScrollingCombatTextMessage.Create()
		Unity.Entities.Entity networkedSequence = this.networkedSequence
		  = entity.
		entityManager. = constant87
		  = entity.
		entityManager. = spawnCommandBuffer
		  = entity.
		entityManager. = constant87
		  = entity.
		entityManager. = spawnCommandBuffer
		  = entity.
		entityManager. = constant87
		  = entity.
		entityManager. = spawnCommandBuffer
		  = entity.
		entityManager. = constant87
		entityManager. = spawnCommandBuffer
		  = entity.
		entityManager.m_EntityDataAccess = constant88
		  = entity.
		entityManager. = spawnCommandBuffer
		  = entity.
		entityManager. = constant88
		  = entity.
		entityManager. = spawnCommandBuffer
		  = entity.
		  = entity.
		entityManager. = constant88
		entityManager. = spawnCommandBuffer
		entityManager. = entity

		Unity.Entities.Entity entity2 = .Instantiate(networkedSequence) //(Entity e)

		[instruction error - managed method being called is null]
		ulong local35 = 0
		  = entity2.

		.AssertEntitySpawnedWithinECB(entity2) //(Entity entity)

		.SetComponent<ProjectM.Equippable>(entity2, local35) //(Entity e, T component)

		T item3 = .Item
		  = .

		.AssertEntitySpawnedWithinECB(entity2) //(Entity entity)

		.SetComponent<ProjectM.Equippable>()

		T item4 = .Item

		.AssertEntitySpawnedWithinECB(entity2) //(Entity entity)

		.SetComponent<ProjectM.Equippable>()

		INSN_18475D844:

		this.set_Item()

		INSN_18475D88B:

		if (constant77 <= local20)
            goto INSN_18475D8DB
        endif
		ulong local44 = 0

		this.set_Item()

		INSN_18475D8DB:

		INSN_18475D8EC:
		  = entity2.

		System.Boolean boolean5 = .HasComponent(entity) //(Entity entity)

		if (boolean5 == False)
            goto INSN_18475D9E2
        endif
		this.getEquipment = constant124
		  = boolean5.
		this.getEquipment = spawnCommandBuffer
		  = boolean5.
		this.getEquipment = constant124
		  = boolean5.
		this.getEquipment = spawnCommandBuffer
		  = boolean5.
		this.getEquipment = constant124
		  = boolean5.
		this.getEquipment = spawnCommandBuffer
		  = boolean5.
		this.getEquipment = constant124
		  = boolean5.
		this.getEquipment = spawnCommandBuffer
		this.getEquipment = constant125
		  = boolean5.
		this.getEquipment = spawnCommandBuffer
		  = boolean5.
		this.getEquipment = constant125
		  = boolean5.
		this.getEquipment = spawnCommandBuffer
		  = boolean5.
		this.getEquipment = constant125
		  = boolean5.
		this.getEquipment = spawnCommandBuffer
		  = boolean5.
		this.getEquipment = boolean5

		System.Boolean isEquipped = .IsEquipped(entity) //(Entity itemEntity)

		INSN_18475D9E2:
		  = entity2.

		System.Boolean boolean6 = .HasComponent(entity) //(Entity entity)

		if (boolean6 != False)
            goto INSN_18475DA0A
        endif
		ulong local51 = 0

		[instruction error - managed method being called is null]

		INSN_18475DA0A:
		  = entity2.

		ProjectM.Buff item5 = local51.Item

		[instruction error - managed method being called is null]

		if (item5 != 0)
            goto INSN_18475E1AD
        endif
		ulong local55 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (local18 == 0)
            goto INSN_18475DABD
        endif
		ulong local57 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (local18 == 0)
            goto INSN_18475DABD
        endif
		ulong local59 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		INSN_18475DABD:

		if (local44 != 0)
            goto INSN_18475E202
        endif

		System.Boolean boolean7 = .HasComponent(local18) //(Entity entity)

		if (boolean7 != False)
            goto INSN_18475E202
        endif

		Unity.Entities.Entity item6 = .Item

		Unity.Entities.Entity entity3 = .Instantiate(item6) //(Entity e)

		T item7 = .Item

		.AssertEntitySpawnedWithinECB(entity3) //(Entity entity)

		.SetComponent<ProjectM.Equippable>()

		System.Boolean boolean8 = .HasComponent(item6) //(Entity entity)

		if (boolean8 == False)
            goto INSN_18475DC2E
        endif

		System.Boolean boolean9 = .HasComponent(entity) //(Entity entity)

		if (boolean9 == False)
            goto INSN_18475DC2E
        endif

		ProjectM.ArmorLevel item8 = .Item

		ProjectM.ArmorLevelSource item9 = .Item

		INSN_18475DC2E:

		System.Boolean boolean10 = .HasComponent(item6) //(Entity entity)

		if (boolean10 == False)
            goto INSN_18475DCBA
        endif

		System.Boolean boolean11 = .HasComponent(entity) //(Entity entity)

		if (boolean11 == False)
            goto INSN_18475DCBA
        endif

		ProjectM.WeaponLevel item10 = .Item

		ProjectM.WeaponLevelSource item11 = .Item

		INSN_18475DCBA:

		System.Boolean boolean12 = .HasComponent(item6) //(Entity entity)

		if (boolean12 == False)
            goto INSN_18475DD46
        endif

		System.Boolean boolean13 = .HasComponent(entity) //(Entity entity)

		if (boolean13 == False)
            goto INSN_18475DD46
        endif

		ProjectM.SpellLevel item12 = .Item

		ProjectM.SpellLevelSource item13 = .Item

		INSN_18475DD46:

		System.Boolean boolean14 = .HasComponent(item6) //(Entity entity)

		if (boolean14 == False)
            goto INSN_18475DDD2
        endif

		System.Boolean boolean15 = .HasComponent(entity) //(Entity entity)

		if (boolean15 == False)
            goto INSN_18475DDD2
        endif

		ProjectM.MiscItemLevel item14 = .Item

		ProjectM.MiscItemLevelSource item15 = .Item

		INSN_18475DDD2:

		System.Boolean boolean16 = .HasComponent(entity) //(Entity entity)

		if (boolean16 == False)
            goto INSN_18475DEAC
        endif

		Unity.Entities.DynamicBuffer`1<T> item16 = .Item

		.AssertEntitySpawnedWithinECB(entity3) //(Entity entity)

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		if (length <= 0)
            goto INSN_18475DEAC
        endif

		T item17 = .Item

		System.Int32 int32 = .Add()
		local18 += 1

		System.Int32 length2 = .Length

		INSN_18475DEAC:

		System.Boolean boolean17 = .HasComponent(entity) //(Entity entity)

		if (boolean17 == False)
            goto INSN_18475DFF0
        endif

		Unity.Entities.DynamicBuffer`1<T> item18 = .Item

		.AssertEntitySpawnedWithinECB(entity3) //(Entity entity)

		[instruction error - managed method being called is null]

		System.Int32 length3 = .Length

		if (length3 <= 0)
            goto INSN_18475DF94
        endif

		T item19 = .Item

		System.Int32 int322 = .Add()
		local18 += 1

		System.Int32 length4 = .Length

		INSN_18475DF94:

		T item20 = .Item
		  = .

		.AssertEntitySpawnedWithinECB(entity3) //(Entity entity)

		[instruction error - managed method being called is null]

		INSN_18475DFF0:

		System.Boolean boolean18 = .HasComponent(entity) //(Entity entity)

		if (boolean18 == False)
            goto INSN_18475E0BF
        endif

		Unity.Entities.DynamicBuffer`1<T> item21 = .Item

		System.Int32 length5 = .Length

		if (length5 <= 0)
            goto INSN_18475E0BF
        endif

		T item22 = .Item
		  = .

		local18.AssertEntitySpawnedWithinECB(entity3) //(Entity entity)

		[instruction error - managed method being called is null]
		local18 += 1

		System.Int32 length6 = local18.Length

		INSN_18475E0BF:

		local18..ctor()

		local18.AssertEntitySpawnedWithinECB(entity3) //(Entity entity)

		local18.SetComponent<ProjectM.Equippable>(entity3, local18) //(Entity e, T component)
		ulong local112 = 0

		local18.AssertEntitySpawnedWithinECB(entity3) //(Entity entity)

		local18.SetComponent<ProjectM.Equippable>(entity3, local112) //(Entity e, T component)

		[instruction error - managed method being called is null]
		  = length6.

		local18.AssertEntitySpawnedWithinECB(entity3) //(Entity entity)

		local18.SetComponent<ProjectM.Equippable>()

		INSN_18475E1AD:
		  = local18.

		ProjectM.Shared.DestroyUtility.Destroy()
		ulong local119 = 0

		[instruction error - managed method being called is null]
		System.Int32 80 = 80

		.SetComponent<ProjectM.Equippable>()

		INSN_18475E202:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipmentSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ReadFromDisplayClass(ProjectM.EquipmentSystem/<>c__DisplayClass5_0& displayClass)
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Shared.Durability> getDurability = displayClass.getDurability
		System.Boolean durabilityDisabled = displayClass.durabilityDisabled
		Unity.Entities.LookupCache m_Cache = displayClass.getDurability.m_Cache
		this.durabilityDisabled = durabilityDisabled
		Unity.Entities.EntityManager entityManager = displayClass.entityManager
		this.getDurability = getDurability
		this.entityManager = entityManager
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Equipment> getEquipment = displayClass.getEquipment
		Unity.Entities.Entity sctPrefabEntity = displayClass.sctPrefabEntity
		this. = m_Cache
		this.sctPrefabEntity = sctPrefabEntity
		Unity.Entities.LookupCache m_Cache2 = displayClass.getEquipment.m_Cache
		Unity.Entities.Entity networkedSequence = displayClass.networkedSequence
		this.getEquipment = getEquipment
		this.networkedSequence = networkedSequence
		EntityCommandBufferSafe spawnCommandBuffer = displayClass.spawnCommandBuffer
		this.getEquipment.m_Cache = m_Cache2
		Unity.Entities.LookupCache m_Cache3 = displayClass.getTranslation.m_Cache
		this.spawnCommandBuffer = spawnCommandBuffer
		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> getTranslation = displayClass.getTranslation
		this.getTranslation = getTranslation
		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> getRotation = displayClass.getRotation
		this.getTranslation.m_Cache = m_Cache3
		Unity.Entities.LookupCache m_Cache4 = displayClass.getRotation.m_Cache
		this.getRotation = getRotation
		EntityCommandBufferSafe destroyCommandBuffer = displayClass.destroyCommandBuffer
		this.getRotation.m_Cache = m_Cache4
		Unity.Entities.LookupCache m_Cache5 = displayClass.getServantPowers.m_Cache
		this.destroyCommandBuffer = destroyCommandBuffer
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ServantPower> getServantPowers = displayClass.getServantPowers
		this.getServantPowers = getServantPowers
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = displayClass.prefabLookupMap
		this.getServantPowers.m_Cache = m_Cache5
		  = displayClass.
		this.prefabLookupMap = prefabLookupMap
		Unity.Entities.BufferFromEntity`1<ProjectM.ModifyUnitStatBuff_DOTS> getModifyStats = displayClass.getModifyStats
		this.getModifyStats = getModifyStats
		this. = m_Cache5
		  = displayClass.
		Unity.Entities.BufferFromEntity`1<ProjectM.ReplaceAbilityOnSlotBuff> getReplaceAbilities = displayClass.getReplaceAbilities
		this.getReplaceAbilities = getReplaceAbilities
		this. = m_Cache5
		  = displayClass.
		Unity.Entities.BufferFromEntity`1<ProjectM.ReplaceAbilityOnSlotWhenMountedBuffElement> getReplaceMountAbilities = displayClass.getReplaceMountAbilities
		this.getReplaceMountAbilities = getReplaceMountAbilities
		this. = m_Cache5
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipmentSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void WriteToDisplayClass(ProjectM.EquipmentSystem/<>c__DisplayClass5_0& displayClass)
		System.Boolean durabilityDisabled = this.durabilityDisabled
		  = this.
		displayClass.durabilityDisabled = durabilityDisabled
		Unity.Entities.EntityManager entityManager = this.entityManager
		displayClass.getDurability = constant1
		displayClass.entityManager = entityManager
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Equipment> getEquipment = this.getEquipment
		Unity.Entities.Entity sctPrefabEntity = this.sctPrefabEntity
		displayClass.getDurability.m_Cache = 
		displayClass.sctPrefabEntity = sctPrefabEntity
		Unity.Entities.LookupCache m_Cache = this.getEquipment.m_Cache
		Unity.Entities.Entity networkedSequence = this.networkedSequence
		displayClass.getEquipment = getEquipment
		displayClass.networkedSequence = networkedSequence
		EntityCommandBufferSafe spawnCommandBuffer = this.spawnCommandBuffer
		displayClass.getEquipment.m_Cache = m_Cache
		Unity.Entities.LookupCache m_Cache2 = this.getTranslation.m_Cache
		displayClass.spawnCommandBuffer = spawnCommandBuffer
		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> getTranslation = this.getTranslation
		displayClass.getTranslation = getTranslation
		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> getRotation = this.getRotation
		displayClass.getTranslation.m_Cache = m_Cache2
		Unity.Entities.LookupCache m_Cache3 = this.getRotation.m_Cache
		displayClass.getRotation = getRotation
		EntityCommandBufferSafe destroyCommandBuffer = this.destroyCommandBuffer
		displayClass.getRotation.m_Cache = m_Cache3
		Unity.Entities.LookupCache m_Cache4 = this.getServantPowers.m_Cache
		displayClass.destroyCommandBuffer = destroyCommandBuffer
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ServantPower> getServantPowers = this.getServantPowers
		displayClass.getServantPowers = getServantPowers
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = this.prefabLookupMap
		displayClass.getServantPowers.m_Cache = m_Cache4
		  = this.
		displayClass.prefabLookupMap = prefabLookupMap
		Unity.Entities.BufferFromEntity`1<ProjectM.ModifyUnitStatBuff_DOTS> getModifyStats = this.getModifyStats
		displayClass.getModifyStats = getModifyStats
		displayClass. = m_Cache4
		  = this.
		Unity.Entities.BufferFromEntity`1<ProjectM.ReplaceAbilityOnSlotBuff> getReplaceAbilities = this.getReplaceAbilities
		displayClass.getReplaceAbilities = getReplaceAbilities
		displayClass. = m_Cache4
		  = this.
		Unity.Entities.BufferFromEntity`1<ProjectM.ReplaceAbilityOnSlotWhenMountedBuffElement> getReplaceMountAbilities = this.getReplaceMountAbilities
		displayClass.getReplaceMountAbilities = getReplaceMountAbilities
		displayClass. = m_Cache4
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipmentSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.EquipmentSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.EquippableData> runtime_equippableData = runtimes.runtime_equippableData
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipmentSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.EquipmentSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Equippable equippable = .For(local5) //(Int32 i)

		    ProjectM.EquippableData equippableData = .For(local5) //(Int32 i)

		    ProjectM.ItemData itemData = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipmentSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.EquipmentSystem componentSystem, ProjectM.EquipmentSystem/<>c__DisplayClass5_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(EquipmentSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass5_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.PrefabGUID>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_PrefabGUID_0 = constant24
		this._ComponentDataFromEntity_PrefabGUID_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Dead> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Dead>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Dead_1 = constant28
		this._ComponentDataFromEntity_Dead_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity3 = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_Translation_2 = constant32
		this._ComponentDataFromEntity_Translation_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Buff> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.Buff>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_Buff_3 = constant36
		this._ComponentDataFromEntity_Buff_3.m_Cache = m_Cache4

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ArmorLevel> componentDataFromEntity5 = .GetComponentDataFromEntity<ProjectM.ArmorLevel>()
		Unity.Entities.LookupCache m_Cache5 = componentDataFromEntity5.m_Cache
		this._ComponentDataFromEntity_ArmorLevel_4 = constant40
		this._ComponentDataFromEntity_ArmorLevel_4.m_Cache = m_Cache5

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ArmorLevelSource> componentDataFromEntity6 = .GetComponentDataFromEntity<ProjectM.ArmorLevelSource>()
		Unity.Entities.LookupCache m_Cache6 = componentDataFromEntity6.m_Cache
		this._ComponentDataFromEntity_ArmorLevelSource_5 = constant44
		this._ComponentDataFromEntity_ArmorLevelSource_5.m_Cache = m_Cache6

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.WeaponLevel> componentDataFromEntity7 = .GetComponentDataFromEntity<ProjectM.WeaponLevel>()
		Unity.Entities.LookupCache m_Cache7 = componentDataFromEntity7.m_Cache
		this._ComponentDataFromEntity_WeaponLevel_6 = constant48
		this._ComponentDataFromEntity_WeaponLevel_6.m_Cache = m_Cache7

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.WeaponLevelSource> componentDataFromEntity8 = .GetComponentDataFromEntity<ProjectM.WeaponLevelSource>()
		Unity.Entities.LookupCache m_Cache8 = componentDataFromEntity8.m_Cache
		this._ComponentDataFromEntity_WeaponLevelSource_7 = constant52
		this._ComponentDataFromEntity_WeaponLevelSource_7.m_Cache = m_Cache8

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.SpellLevel> componentDataFromEntity9 = .GetComponentDataFromEntity<ProjectM.SpellLevel>()
		Unity.Entities.LookupCache m_Cache9 = componentDataFromEntity9.m_Cache
		this._ComponentDataFromEntity_SpellLevel_8 = constant53
		this._ComponentDataFromEntity_SpellLevel_8.m_Cache = m_Cache9

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.SpellLevelSource> componentDataFromEntity10 = .GetComponentDataFromEntity<ProjectM.SpellLevelSource>()
		Unity.Entities.LookupCache m_Cache10 = componentDataFromEntity10.m_Cache
		this._ComponentDataFromEntity_SpellLevelSource_9 = constant60
		this._ComponentDataFromEntity_SpellLevelSource_9.m_Cache = m_Cache10

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.MiscItemLevel> componentDataFromEntity11 = .GetComponentDataFromEntity<ProjectM.MiscItemLevel>()
		Unity.Entities.LookupCache m_Cache11 = componentDataFromEntity11.m_Cache
		this._ComponentDataFromEntity_MiscItemLevel_10 = constant64
		this._ComponentDataFromEntity_MiscItemLevel_10.m_Cache = m_Cache11

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.MiscItemLevelSource> componentDataFromEntity12 = .GetComponentDataFromEntity<ProjectM.MiscItemLevelSource>()
		Unity.Entities.LookupCache m_Cache12 = componentDataFromEntity12.m_Cache
		this._ComponentDataFromEntity_MiscItemLevelSource_11 = constant68
		this._ComponentDataFromEntity_MiscItemLevelSource_11.m_Cache = m_Cache12

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ReplaceAbilityOnSlotData> componentDataFromEntity13 = .GetComponentDataFromEntity<ProjectM.ReplaceAbilityOnSlotData>()
		Unity.Entities.LookupCache m_Cache13 = componentDataFromEntity13.m_Cache
		this._ComponentDataFromEntity_ReplaceAbilityOnSlotData_12 = constant70
		this._ComponentDataFromEntity_ReplaceAbilityOnSlotData_12.m_Cache = m_Cache13
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipmentSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.EquipmentSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/ProjectM.RunWithoutJobSystem_000004C4$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipmentSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.EquipmentSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1 <>c__DisplayClass_OnUpdate_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.EquipmentSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.EquipmentSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1>()
		return


