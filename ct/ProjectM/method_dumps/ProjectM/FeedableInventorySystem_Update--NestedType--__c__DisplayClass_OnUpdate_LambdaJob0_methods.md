Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.FeedableInventorySystem_Update/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.FeedableInventory& feedableInventory, ProjectM.Health& health)
		ulong local6 = 0

		if (feedableInventory.IsActive != False)
		    ulong local9 = 0
		    ulong local11 = 0

		    if (feedableInventory.IsFed != local9)
		        ulong local12 = 0

		        [instruction error - managed method being called is null]

		        if (local6 == 0)

		            System.Boolean boolean = .HasComponent(local12) //(Entity entity)

		            if (boolean != False)
		                this._ComponentDataFromEntity_UnitStats_0 = constant17
		                  = boolean.
		                this._ComponentDataFromEntity_UnitStats_0 = 
		                  = boolean.
		                this._ComponentDataFromEntity_UnitStats_0 = constant17
		                  = boolean.
		                this._ComponentDataFromEntity_UnitStats_0 = 
		                  = boolean.
		                this._ComponentDataFromEntity_UnitStats_0 = constant17
		                  = boolean.
		                this._ComponentDataFromEntity_UnitStats_0 = 
		                  = boolean.
		                this._ComponentDataFromEntity_UnitStats_0 = constant17
		                  = boolean.
		                this._ComponentDataFromEntity_UnitStats_0 = 

		                if (boolean == False)
		                    ProjectM.ModificationId healthRegenModifier = feedableInventory.HealthRegenModifier
		                    this._ComponentDataFromEntity_UnitStats_0 = constant18
		                      = boolean.
		                    this._ComponentDataFromEntity_UnitStats_0 = 
		                      = boolean.
		                    this._ComponentDataFromEntity_UnitStats_0 = constant18
		                      = boolean.
		                    this._ComponentDataFromEntity_UnitStats_0 = 
		                      = boolean.
		                    this._ComponentDataFromEntity_UnitStats_0 = constant18
		                      = boolean.
		                    this._ComponentDataFromEntity_UnitStats_0 = 
		                      = boolean.
		                    this._ComponentDataFromEntity_UnitStats_0 = boolean

		                    Unity.Entities.DynamicBuffer`1<T> item = .Item
		                    System.Int32 local17 = healthRegenModifier.Id

		                    System.Boolean boolean2 = .RemoveModification()
		                    ulong local20 = 0
		                    feedableInventory.HealthRegenModifier = local20
		                      = local20.
		                    System.Int32 128 = 128
		                    local17. = constant23
		                    local17. = 
		                    local17. = constant23
		                    local17. = 
		                    local17. = constant23
		                    local17. = 
		                    local17. = constant23
		                    local17. = 

		                    if (boolean != False)
                                goto INSN_18196CDD0
                            endif
		                    local17.m_value = constant23
		                    local17. = 
		                    local17. = constant23
		                    local17. = 
		                    local17. = constant23
		                    local17. = 
		                    local17. = 128
		                endif
                        
		                System.Single feedProgressTime = feedableInventory.FeedProgressTime
		                feedableInventory.FeedProgressTime = feedProgressTime
		                feedableInventory.IsFed = local9
		                feedableInventory.FeedProgressTime = local9
		            endif
                    

		            if (feedableInventory.IsFed != False)
                        goto INSN_18196D205
                    endif
		            Unity.Entities.ComponentDataFromEntity`1<ProjectM.InventoryOwner> getInventoryOwner = this.getInventoryOwner
		              = feedableInventory.
		            Unity.Entities.LookupCache m_Cache = this.getInventoryOwner.m_Cache
		              = this.

		            System.Boolean boolean3 = ProjectM.InventoryUtilities.TryGetInventory()

		            if (boolean3 == False)
                        goto INSN_18196CF25
                    endif
		            ProjectM.PrefabGUID requiredItemType = feedableInventory.RequiredItemType

		            System.Int32 itemAmount = ProjectM.InventoryUtilities.GetItemAmount(local6, requiredItemType) //(NativeArray`1 inventory, PrefabGUID type)

		            if (itemAmount <= 0)
                        goto INSN_18196CF25
                    endif

		            .Add()

		            INSN_18196CF25:
		            ulong local29 = 0

		            [instruction error - managed method being called is null]

		            if (itemAmount == 0)
                        goto INSN_18196D157
                    endif

		            System.Boolean boolean4 = .HasComponent(local29) //(Entity entity)

		            if (boolean4 == False)
                        goto INSN_18196D157
                    endif
		            this._ComponentDataFromEntity_UnitStats_0 = constant42
		              = boolean4.
		            this._ComponentDataFromEntity_UnitStats_0 = m_Cache
		              = boolean4.
		            this._ComponentDataFromEntity_UnitStats_0 = constant42
		              = boolean4.
		            this._ComponentDataFromEntity_UnitStats_0 = m_Cache
		              = boolean4.
		            this._ComponentDataFromEntity_UnitStats_0 = constant42
		              = boolean4.
		            this._ComponentDataFromEntity_UnitStats_0 = m_Cache
		              = boolean4.
		            this._ComponentDataFromEntity_UnitStats_0 = constant42
		              = boolean4.
		            this._ComponentDataFromEntity_UnitStats_0 = m_Cache

		            if (boolean4 != False)
                        goto INSN_18196CF92
                    endif
		            this._ComponentDataFromEntity_UnitStats_0 = constant43
		              = boolean4.
		            this._ComponentDataFromEntity_UnitStats_0 = m_Cache
		              = boolean4.
		            this._ComponentDataFromEntity_UnitStats_0 = constant43
		              = boolean4.
		            this._ComponentDataFromEntity_UnitStats_0 = m_Cache
		              = boolean4.
		            this._ComponentDataFromEntity_UnitStats_0 = constant43
		              = boolean4.
		            this._ComponentDataFromEntity_UnitStats_0 = m_Cache
		              = boolean4.
		            this._ComponentDataFromEntity_UnitStats_0 = boolean4

		            Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		            ProjectM.ModificationId modificationId = .ApplyModification()
		            feedableInventory.HealthRegenModifier = modificationId
		              = modificationId.
		            this.feedEntries.m_DeprecatedAllocator = constant49
		              = modificationId.
		            this.feedEntries.m_DeprecatedAllocator = m_Cache
		              = modificationId.
		            this.feedEntries.m_DeprecatedAllocator = constant49
		              = modificationId.
		            this.feedEntries.m_DeprecatedAllocator = m_Cache
		              = modificationId.
		            this.feedEntries.m_DeprecatedAllocator = constant49
		              = modificationId.
		            this.feedEntries.m_DeprecatedAllocator = m_Cache
		              = modificationId.
		            this.feedEntries.m_DeprecatedAllocator = constant49
		            this.feedEntries.m_DeprecatedAllocator = m_Cache

		            if (boolean4 != False)
                        goto INSN_18196D0B0
                    endif
		              = modificationId.
		            this.feedEntries.m_DeprecatedAllocator = constant50
		              = modificationId.
		            this.feedEntries.m_DeprecatedAllocator = m_Cache
		              = modificationId.
		            this.feedEntries.m_DeprecatedAllocator = constant50
		              = modificationId.
		            this.feedEntries.m_DeprecatedAllocator = m_Cache
		              = modificationId.
		              = modificationId.
		            this.feedEntries.m_DeprecatedAllocator = constant50
		            this.feedEntries.m_DeprecatedAllocator = m_Cache
		            this.feedEntries.m_DeprecatedAllocator = modificationId

		            INSN_18196D157:
		            System.Single damageTickTime = feedableInventory.DamageTickTime
		            feedableInventory.DamageTickTime = damageTickTime
		            System.UInt16 _Identifier = health.MaxHealth._Identifier
		            EntityCommandBufferSafe healthChangeCommandBuffer = this.healthChangeCommandBuffer

		            [instruction error - managed method being called is null]
		            ulong local44 = 0

		            [instruction error - managed method being called is null]
		            System.Single local45 = local43 / 100

		            Unity.Entities.Entity entity = ProjectM.StatChangeEvent.CreateStatChangeEvent()
		            System.Single damageTickDuration = feedableInventory.DamageTickDuration
		            feedableInventory.DamageTickTime = damageTickDuration

		            INSN_18196D205:
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.FeedableInventorySystem_Update/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.FeedableInventorySystem_Update/<>c__DisplayClass3_0& displayClass)
		Unity.Entities.BufferFromEntity`1<ProjectM.FloatModificationBuffer> getFloatModifications = displayClass.getFloatModifications
		System.Single deltaTime = displayClass.deltaTime
		  = displayClass.
		this.deltaTime = deltaTime
		this.getFloatModifications = getFloatModifications
		this. = 
		  = displayClass.
		Unity.Entities.BufferFromEntity`1<ProjectM.InventoryBuffer> getInventoryBuffer = displayClass.getInventoryBuffer
		this.getInventoryBuffer = getInventoryBuffer
		this. = 
		Unity.Entities.LookupCache m_Cache = displayClass.getInventoryOwner.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.InventoryOwner> getInventoryOwner = displayClass.getInventoryOwner
		this.getInventoryOwner = getInventoryOwner
		Unity.Collections.NativeList`1<Unity.Entities.Entity> feedEntries = displayClass.feedEntries
		this.getInventoryOwner.m_Cache = m_Cache
		Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = displayClass.modificationStruct.ModificationReferences
		this.feedEntries = feedEntries
		ProjectM.ModificationStructure modificationStruct = displayClass.modificationStruct
		this.modificationStruct = modificationStruct
		EntityCommandBufferSafe healthChangeCommandBuffer = displayClass.healthChangeCommandBuffer
		this.modificationStruct.ModificationReferences = modificationReferences
		this.healthChangeCommandBuffer = healthChangeCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FeedableInventorySystem_Update/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.FeedableInventorySystem_Update/<>c__DisplayClass3_0& displayClass)
		System.Single deltaTime = this.deltaTime
		  = this.
		displayClass.deltaTime = deltaTime
		displayClass.getFloatModifications = constant1
		displayClass. = 
		  = this.
		Unity.Entities.BufferFromEntity`1<ProjectM.InventoryBuffer> getInventoryBuffer = this.getInventoryBuffer
		displayClass.getInventoryBuffer = getInventoryBuffer
		displayClass. = 
		Unity.Entities.LookupCache m_Cache = this.getInventoryOwner.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.InventoryOwner> getInventoryOwner = this.getInventoryOwner
		displayClass.getInventoryOwner = getInventoryOwner
		Unity.Collections.NativeList`1<Unity.Entities.Entity> feedEntries = this.feedEntries
		displayClass.getInventoryOwner.m_Cache = m_Cache
		Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = this.modificationStruct.ModificationReferences
		displayClass.feedEntries = feedEntries
		ProjectM.ModificationStructure modificationStruct = this.modificationStruct
		displayClass.modificationStruct = modificationStruct
		EntityCommandBufferSafe healthChangeCommandBuffer = this.healthChangeCommandBuffer
		displayClass.modificationStruct.ModificationReferences = modificationReferences
		displayClass.healthChangeCommandBuffer = healthChangeCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FeedableInventorySystem_Update/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.FeedableInventorySystem_Update/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FeedableInventorySystem_Update/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.FeedableInventorySystem_Update/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.FeedableInventory feedableInventory = .For(local5) //(Int32 i)

		    ProjectM.Health health = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FeedableInventorySystem_Update/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.FeedableInventorySystem_Update componentSystem, ProjectM.FeedableInventorySystem_Update/<>c__DisplayClass3_0& displayClass)

		if (constant1 == 0)
		endif
        

		.ScheduleTimeInitialize(componentSystem) //(FeedableInventorySystem_Update componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass3_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.UnitStats> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.UnitStats>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_UnitStats_0 = constant9
		this._ComponentDataFromEntity_UnitStats_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.FeedableInventorySystem_Update/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.FeedableInventorySystem_Update/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_00000D0F$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FeedableInventorySystem_Update/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.FeedableInventorySystem_Update/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.FeedableInventorySystem_Update/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.FeedableInventorySystem_Update/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


