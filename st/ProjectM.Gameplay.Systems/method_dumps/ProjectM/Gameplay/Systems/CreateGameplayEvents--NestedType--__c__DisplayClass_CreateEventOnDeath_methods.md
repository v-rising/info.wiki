Type: <>c__DisplayClass_CreateEventOnDeath


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnDeath
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.DeathEvent& triggerEvent)

		ProjectM.Shared.DestroyUtility.Destroy()

		System.Boolean boolean = .HasComponent()
		ulong local7 = 0

		if (boolean != False)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Int32 length = .Length

		    if (length > 0)

		        T item2 = .Item
		          = .

		        if (constant21 == 2)

		            T item3 = .Item
		              = .

		            T item4 = .Item

		            ProjectM.GameplayEvent.Create()
		        endif
                
		        local7 += 1

		        System.Int32 length2 = .Length
		    endif
            

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 == False)
                goto INSN_180816EFF
            endif

		    ..ctor(2) //(Allocator allocator)

		    Unity.Entities.DynamicBuffer`1<T> item5 = .Item

		    Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()

		    .AddRange()

		    .Add()

		    System.Int32 length3 = .Length

		    if (length3 <= 0)
                goto INSN_180816EF7
            endif

		    T item6 = .Item
		      = .

		    System.Boolean boolean3 = .HasComponent(entity) //(Entity entity)

		    if (boolean3 == False)
                goto INSN_180816EDB
            endif

		    System.Boolean boolean4 = .HasComponent(entity) //(Entity entity)

		    if (boolean4 == False)
                goto INSN_180816EDB
            endif

		    Unity.Entities.DynamicBuffer`1<T> item7 = .Item

		    System.Int32 length4 = .Length

		    if (length4 <= 0)
                goto INSN_180816ED7
            endif

		    T item8 = .Item

		    if ( != 0)
                goto INSN_180816EBD
            endif

		    T item9 = .Item
		      = .

		    T item10 = .Item
		    ulong local33 = 0

		    ProjectM.GameplayEvent.Create()

		    INSN_180816EBD:
		    local7 += 1

		    System.Int32 length5 = .Length

		    INSN_180816ED7:

		    INSN_180816EDB:
		    local7 += 1

		    System.Int32 length6 = .Length

		    INSN_180816EF7:

		    INSN_180816EFF:
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnDeath
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.CreateGameplayEvents/<>c__DisplayClass11_0& displayClass)
		Unity.Entities.EntityCommandBuffer commandBuffer = displayClass.commandBuffer
		  = displayClass.
		this.commandBuffer = commandBuffer
		Unity.Entities.BufferFromEntity`1<ProjectM.CreateGameplayEventOnDeath> getCreateGameplayEventOnDeath = displayClass.getCreateGameplayEventOnDeath
		this.getCreateGameplayEventOnDeath = getCreateGameplayEventOnDeath
		this. = 
		  = displayClass.
		Unity.Entities.BufferFromEntity`1<ProjectM.AttachedBuffer> getAttachedBuffer = displayClass.getAttachedBuffer
		this.getAttachedBuffer = getAttachedBuffer
		this. = 
		Unity.Entities.LookupCache m_Cache = displayClass.getBuff.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Buff> getBuff = displayClass.getBuff
		this.getBuff = getBuff
		this.getBuff.m_Cache = m_Cache
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnDeath
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.CreateGameplayEvents/<>c__DisplayClass11_0& displayClass)
		  = this.
		displayClass.commandBuffer = constant1
		Unity.Entities.BufferFromEntity`1<ProjectM.CreateGameplayEventOnDeath> getCreateGameplayEventOnDeath = this.getCreateGameplayEventOnDeath
		displayClass.getCreateGameplayEventOnDeath = getCreateGameplayEventOnDeath
		displayClass. = 
		  = this.
		Unity.Entities.BufferFromEntity`1<ProjectM.AttachedBuffer> getAttachedBuffer = this.getAttachedBuffer
		displayClass.getAttachedBuffer = getAttachedBuffer
		displayClass. = 
		Unity.Entities.LookupCache m_Cache = this.getBuff.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Buff> getBuff = this.getBuff
		displayClass.getBuff = getBuff
		displayClass.getBuff.m_Cache = m_Cache
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnDeath
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnDeath/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnDeath
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnDeath/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.DeathEvent deathEvent = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnDeath
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.CreateGameplayEvents componentSystem, ProjectM.Gameplay.Systems.CreateGameplayEvents/<>c__DisplayClass11_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(CreateGameplayEvents componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass11_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Translation_0 = constant13
		this._ComponentDataFromEntity_Translation_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> componentDataFromEntity2 = .GetComponentDataFromEntity<Unity.Transforms.Rotation>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Rotation_1 = constant15
		this._ComponentDataFromEntity_Rotation_1.m_Cache = m_Cache2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnDeath
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		if (constant1 == 0)
		endif
        

		ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnDeath/ProjectM.Gameplay.Systems.RunWithoutJobSystem_0000128C$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnDeath
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnDeath <>c__DisplayClass_CreateEventOnDeath = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnDeath>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnDeath>()
		return


