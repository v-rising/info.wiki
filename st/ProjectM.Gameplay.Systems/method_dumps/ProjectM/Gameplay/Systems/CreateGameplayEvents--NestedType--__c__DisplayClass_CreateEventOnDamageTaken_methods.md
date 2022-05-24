Type: <>c__DisplayClass_CreateEventOnDamageTaken


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnDamageTaken
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.DamageTakenEvent& takeDamageEvent)
		ulong local3 = 0

		ProjectM.Shared.DestroyUtility.Destroy()
		ulong local6 = 0

		if ( > local6)
		    ulong local7 = 0
		    Unity.Collections.NativeArray`1<Unity.Entities.Entity> createOnDamageTakenEntities = this.createOnDamageTakenEntities

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Boolean boolean = .HasComponent()

		    if (boolean != False)

		        ProjectM.EntityOwner item2 = .Item
		    endif
            
		    ulong local13 = 0

		    System.Int32 length = .Length

		    if (length <= 0)
                goto INSN_180816581
            endif

		    T item3 = .Item
		      = .

		    if (takeDamageEvent.IsDoT == False)
                goto INSN_180816314
            endif

		    if (constant24 == 0)
                goto INSN_180816557
            endif

		    INSN_180816314:
		    Unity.Entities.Entity source = takeDamageEvent.Source

		    System.Boolean boolean2 = .HasComponent(source) //(Entity entity)

		    if (boolean2 == False)
                goto INSN_180816343
            endif

		    ProjectM.EntityOwner item4 = .Item

		    INSN_180816343:

		    System.Boolean boolean3 = .CheckConditionGroup()

		    if (boolean3 == False)
                goto INSN_180816557
            endif

		    if (boolean3 == False)
                goto INSN_18081643D
            endif

		    if (boolean3 == True)
                goto INSN_1808163FA
            endif

		    if (boolean3 == True)
                goto INSN_18081639D
            endif

		    if (boolean3 != True)
                goto INSN_180816493
            endif

		    INSN_18081639D:

		    System.Boolean boolean4 = .HasComponent()

		    if (boolean4 == False)
                goto INSN_180816557
            endif

		    T item5 = .Item

		    [instruction error - managed method being called is null]

		    if (item5 == 0)
                goto INSN_180816493
            endif

		    INSN_1808163FA:

		    System.Boolean boolean5 = .HasComponent()

		    if (boolean5 == False)
                goto INSN_180816557
            endif

		    ProjectM.EntityOwner item6 = .Item

		    [instruction error - managed method being called is null]

		    if (item6 == 0)
                goto INSN_180816493
            endif

		    INSN_18081643D:

		    System.Boolean boolean6 = .HasComponent()

		    if (boolean6 == False)
                goto INSN_180816557
            endif

		    T item7 = .Item

		    [instruction error - managed method being called is null]

		    if (item7 != 0)
                goto INSN_180816557
            endif

		    INSN_180816493:

		    T item8 = .Item
		      = .

		    T item9 = .Item

		    ProjectM.GameplayEvent.Create()

		    INSN_180816557:
		    local13 += 1

		    System.Int32 length2 = .Length

		    INSN_180816581:
		    local7 += 8
		    item4 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnDamageTaken
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.CreateGameplayEvents/<>c__DisplayClass11_0& displayClass)
		Unity.Entities.EntityCommandBuffer commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		Unity.Collections.NativeArray`1<Unity.Entities.Entity> createOnDamageTakenEntities = displayClass.createOnDamageTakenEntities
		this.createOnDamageTakenEntities = createOnDamageTakenEntities
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnDamageTaken
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.CreateGameplayEvents/<>c__DisplayClass11_0& displayClass)
		displayClass.commandBuffer = constant1
		Unity.Collections.NativeArray`1<Unity.Entities.Entity> createOnDamageTakenEntities = this.createOnDamageTakenEntities
		displayClass.createOnDamageTakenEntities = createOnDamageTakenEntities
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnDamageTaken
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnDamageTaken/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnDamageTaken
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnDamageTaken/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.DamageTakenEvent damageTakenEvent = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnDamageTaken
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.CreateGameplayEvents componentSystem, ProjectM.Gameplay.Systems.CreateGameplayEvents/<>c__DisplayClass11_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(CreateGameplayEvents componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass11_0& displayClass)

		Unity.Entities.BufferFromEntity`1<ProjectM.CreateGameplayEventOnDamageTaken> bufferFromEntity = .GetBufferFromEntity<ProjectM.CreateGameplayEventOnDamageTaken>()
		  = bufferFromEntity.
		this._BufferFromEntity_CreateGameplayEventOnDamageTaken_0 = constant16
		this. = 

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityOwner> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.EntityOwner>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_EntityOwner_1 = constant20
		this._ComponentDataFromEntity_EntityOwner_1.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Buff> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Buff>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Buff_2 = constant24
		this._ComponentDataFromEntity_Buff_2.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.SpellTarget> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.SpellTarget>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_SpellTarget_3 = constant28
		this._ComponentDataFromEntity_SpellTarget_3.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity4 = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_Translation_4 = constant32
		this._ComponentDataFromEntity_Translation_4.m_Cache = m_Cache4

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> componentDataFromEntity5 = .GetComponentDataFromEntity<Unity.Transforms.Rotation>()
		Unity.Entities.LookupCache m_Cache5 = componentDataFromEntity5.m_Cache
		this._ComponentDataFromEntity_Rotation_5 = constant34
		this._ComponentDataFromEntity_Rotation_5.m_Cache = m_Cache5
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnDamageTaken
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnDamageTaken <>c__DisplayClass_CreateEventOnDamageTaken = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnDamageTaken>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnDamageTaken>()
		return


