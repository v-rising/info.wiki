Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.ConsumeRevealedMapEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.RevealedMapEvent& revealedMapEvent)
		ulong local4 = 0

		System.Boolean boolean = this.TryFindZoneForWorldZoneId()

		if (boolean != False)
		    ProjectM.ConsumeRevealedMapEventSystem <>4__this = this.<>4__this
		    ulong local8 = 0

		    Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		    System.Boolean boolean2 = <>4__this.HasComponent<ProjectM.Terrain.RevealedMap_Client>(local8) //(Entity entity)

		    if (boolean2 != False)

		        Unity.Entities.DynamicBuffer`1<T> item = <>4__this.Item

		        Unity.Entities.DynamicBuffer`1<System.Byte> dynamicBuffer = <>4__this.Reinterpret<System.Byte>()
		        System.Int32 packedBufferLength = revealedMapEvent.PackedBufferLength

		        <>4__this.ResizeUninitialized(packedBufferLength) //(Int32 length)

		        if (revealedMapEvent.PackedBufferLength > local4)
		            System.Int32 2 = 2
		            ulong local14 = 0
		            ulong local15 = 0

		            System.Boolean isBitSet = ProjectM.ConsumeRevealedMapEventSystem.IsBitSet()

		            <>4__this.set_Item(local15, local14) //(Int32 index, T value)
		            ulong local17 = 0
		            System.Int32 1 = 1

		            System.Boolean isBitSet2 = ProjectM.ConsumeRevealedMapEventSystem.IsBitSet()

		            <>4__this.set_Item(1, local17) //(Int32 index, T value)
		            ulong local19 = 0
		            System.Int32 2 = 2

		            System.Boolean isBitSet3 = ProjectM.ConsumeRevealedMapEventSystem.IsBitSet()

		            <>4__this.set_Item(2, local19) //(Int32 index, T value)
		            ulong local21 = 0
		            System.Int32 3 = 3

		            System.Boolean isBitSet4 = ProjectM.ConsumeRevealedMapEventSystem.IsBitSet()

		            <>4__this.set_Item(3, local21) //(Int32 index, T value)
		            ulong local23 = 0
		            System.Int32 4 = 4

		            System.Boolean isBitSet5 = ProjectM.ConsumeRevealedMapEventSystem.IsBitSet()

		            <>4__this.set_Item(4, local23) //(Int32 index, T value)
		            ulong local25 = 0
		            System.Int32 5 = 5

		            System.Boolean isBitSet6 = ProjectM.ConsumeRevealedMapEventSystem.IsBitSet()

		            <>4__this.set_Item(5, local25) //(Int32 index, T value)
		            ulong local27 = 0
		            System.Int32 6 = 6

		            System.Boolean isBitSet7 = ProjectM.ConsumeRevealedMapEventSystem.IsBitSet()

		            <>4__this.set_Item(6, local27) //(Int32 index, T value)
		            ulong local29 = 0
		            System.Int32 7 = 7

		            System.Boolean isBitSet8 = ProjectM.ConsumeRevealedMapEventSystem.IsBitSet()

		            <>4__this.set_Item(7, local29) //(Int32 index, T value)
		            local4 += 1
		             += 8
		        endif
                

		        .DestroyEntity(entity) //(Entity e)
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ConsumeRevealedMapEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.ConsumeRevealedMapEventSystem/<>c__DisplayClass4_0& displayClass)
		  = displayClass.
		this.worldZones = constant1
		  = displayClass.
		ProjectM.ConsumeRevealedMapEventSystem <>4__this = displayClass.<>4__this
		this. = 
		this.<>4__this = <>4__this
		this. = constant1
		Unity.Entities.EntityCommandBuffer commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ConsumeRevealedMapEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.ConsumeRevealedMapEventSystem/<>c__DisplayClass4_0& displayClass)
		  = this.
		displayClass.worldZones = constant1
		  = this.
		displayClass. = 
		displayClass. = constant1
		ProjectM.ConsumeRevealedMapEventSystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this
		Unity.Entities.EntityCommandBuffer commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ConsumeRevealedMapEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.ConsumeRevealedMapEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ConsumeRevealedMapEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.ConsumeRevealedMapEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.RevealedMapEvent revealedMapEvent = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ConsumeRevealedMapEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.ConsumeRevealedMapEventSystem componentSystem, ProjectM.ConsumeRevealedMapEventSystem/<>c__DisplayClass4_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ConsumeRevealedMapEventSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass4_0& displayClass)

		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.RevealedMap_Client> bufferFromEntity = .GetBufferFromEntity<ProjectM.Terrain.RevealedMap_Client>()
		  = bufferFromEntity.
		this._BufferFromEntity_RevealedMap_Client_0 = constant9
		this. = 
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ConsumeRevealedMapEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ConsumeRevealedMapEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ConsumeRevealedMapEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.ConsumeRevealedMapEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


