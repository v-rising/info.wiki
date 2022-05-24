Type: SpawnMinionOnGameplayEventAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnMinionOnGameplayEventAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		System.Int32 88 = 88
		ulong local6 = 0

		UnityEngine.Component safeAdditionalEntityCreationTarget = GameDataConversionUtilities.GetSafeAdditionalEntityCreationTarget(conversionSystem) //(GameObjectConversionSystem conversionSystem)

		Unity.Entities.Entity entity = conversionSystem.CreateAdditionalEntity(safeAdditionalEntityCreationTarget) //(Component component)

		Unity.Entities.DynamicBuffer`1<ProjectM.SpawnMinionOnGameplayEventSpawnBuffElement> dynamicBuffer = conversionSystem.AddBuffer<ProjectM.SpawnMinionOnGameplayEventSpawnBuffElement>()
		ProjectM.SpawnMinionOnGameplayEventAuthoring/SpawnBuffElement_Editor[] spawnBuffs = this.SpawnBuffs
		ulong local13 = 0
		ulong local14 = 0
		System.Int32 length = spawnBuffs.Length

		if (local14 < length)
		    ProjectM.SpawnMinionOnGameplayEventAuthoring/SpawnBuffElement_Editor spawnBuffElement_Editor = spawnBuffs[local13]
		    ProjectM.WeakAssetReference`1<ProjectM.PrefabGuidComponent> buff = spawnBuffElement_Editor.Buff

		    if (buff != 0)
		        ulong local18 = 0

		        ProjectM.PrefabGUID prefabGUID = buff.GetPrefabGUID()
		        ProjectM.SpawnMinionOnGameplayEventWho buffTarget = spawnBuffElement_Editor.BuffTarget

		        System.Int32 int32 = buff.Add(local18) //(T elem)
		    endif
            
		    local13 += 1
		endif
        
		ProjectM.WeakAssetReference`1<ProjectM.PrefabGuidComponent> minionPrefab = this.MinionPrefab

		ProjectM.PrefabGUID prefabGUID2 = minionPrefab.GetPrefabGUID()
		System.Single minDistance = this.MinDistance
		System.Single maxDistance = this.MaxDistance
		ProjectM.SpawnMiniononGameplayEventLocation location = this.Location
		ProjectM.SpawnMinionOnGameplayEventRotation rotation = this.Rotation
		System.Boolean includeInMinionCount = this.IncludeInMinionCount
		System.Boolean canBeConsumed = this.CanBeConsumed
		ProjectM.MinionMasterDeathAction masterDeathAction = this.MasterDeathAction
		System.Single eventTargetAggroBoost = this.EventTargetAggroBoost

		if (masterDeathAction != 3)
            goto INSN_1847E7459
        endif
		ProjectM.WeakAssetReference`1<ProjectM.PrefabGuidComponent> masterDeathActionBuff = this.MasterDeathActionBuff

		ProjectM.PrefabGUID prefabGUID3 = masterDeathActionBuff.GetPrefabGUID()

		INSN_1847E7459:
		ProjectM.Sequencer.SequenceField spawnSequence = this.SpawnSequence

		if (spawnSequence != 0)
            goto INSN_1847E7472
        endif

		[instruction error - managed method being called is null]

		INSN_1847E7472:

		ProjectM.SequenceGUID sequenceGUID = spawnSequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		ProjectM.SpawnMinionOnGameplayEventAuthoring/StatsOverrides_Editor statsOverrides = this.StatsOverrides
		ulong local42 = 0

		ProjectM.SpawnMinionOnGameplayEventStatsOverrides spawnMinionOnGameplayEventStatsOverrides = spawnSequence.ToRuntimeFormat()
		System.Boolean triggerMasterDeathActionOnDowned = this.TriggerMasterDeathActionOnDowned

		base.ConvertEventIds()
		ProjectM.GameplayConditionGroupData_Editor_Parent conditional = this.Conditional

		System.Int32 int322 = conditional.Convert(entity, local42) //(Entity entity, EntityManager entityManager)

		System.Boolean boolean = conditional.HasComponent<ProjectM.SpawnMinionOnGameplayEvent>(entity) //(Entity entity)

		if (boolean != False)
            goto INSN_1847E753C
        endif

		Unity.Entities.DynamicBuffer`1<ProjectM.SpawnMinionOnGameplayEvent> dynamicBuffer2 = conditional.AddBuffer<ProjectM.SpawnMinionOnGameplayEvent>(entity) //(Entity entity)

		INSN_1847E753C:

		Unity.Entities.DynamicBuffer`1<ProjectM.SpawnMinionOnGameplayEvent> buffer = conditional.GetBuffer<ProjectM.SpawnMinionOnGameplayEvent>(entity) //(Entity entity)

		System.Int32 int323 = .Add(entity) //(T elem)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnMinionOnGameplayEventAuthoring
	System.Void .ctor()
		this.Count = 1
		this.IncludeInMinionCount = True
		this.TriggerMasterDeathActionOnDowned = True

		base..ctor()
		return


