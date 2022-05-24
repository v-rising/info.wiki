Type: <>c__DisplayClass_DestroyCritters


	Generated Pseudocode:

	Declaring Type: CritterGroupSystem/<>c__DisplayClass_DestroyCritters
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.CritterGroup& critterGroup, Unity.Entities.DynamicBuffer`1<ProjectM.CritterDataBuffer>& buffer)
		ulong local4 = 0

		if (critterGroup.State != 2)

		    if (critterGroup.InnerActiveSphere == local4)
		        ulong local5 = 0
		        critterGroup.State = local5

		        System.Int32 length = .Length
		        System.Int32 local8 = length - 1

		        if (local8 > -1)

		            ProjectM.CritterDataBuffer item = .Item

		            .Add()
		        endif
                

		        if (critterGroup.IsTemporary == False)
                    goto INSN_1846FB30C
                endif
		        System.Single deltaTime = this.deltaTime
		        critterGroup.CurrentAliveTime = deltaTime

		        if (deltaTime <= critterGroup.MaxAliveTime)
                    goto INSN_1846FB30C
                endif

		        if (critterGroup.State != 0)
                    goto INSN_1846FB30C
                endif
		    else

		        System.Int32 length2 = .Length
		        System.Int32 local15 = length2 - 1

		        if (local15 > -1)

		            ProjectM.CritterDataBuffer item2 = .Item

		            ProjectM.CritterData componentData = .GetComponentData<ProjectM.CritterData>()
		            System.Single single = componentData.EscapePosition.z

		            if (single != 1.401298464324817E-44)
		            else

		                .Add()
		            endif
                    

		            if (1 == 0)
                        goto INSN_1846FB30C
                    endif
		        endif
                
		        critterGroup.State = 3

		        if (critterGroup.IsTemporary == False)
                    goto INSN_1846FB30C
                endif
		    endif
            

		    .Add()

		    INSN_1846FB30C:
		    return



	Generated Pseudocode:

	Declaring Type: CritterGroupSystem/<>c__DisplayClass_DestroyCritters
	System.Void ReadFromDisplayClass(CritterGroupSystem/<>c__DisplayClass7_0& displayClass)
		Unity.Collections.NativeList`1<CritterGroupSystem/CritterDespawnData> destroyCritters = displayClass.destroyCritters
		Unity.Entities.EntityManager entityManager = displayClass.entityManager
		this.entityManager = entityManager
		System.Single deltaTime = displayClass.deltaTime
		this.destroyCritters = destroyCritters
		this.deltaTime = deltaTime
		Unity.Collections.NativeList`1<Unity.Entities.Entity> destroyGroups = displayClass.destroyGroups
		this.destroyGroups = destroyGroups
		return



	Generated Pseudocode:

	Declaring Type: CritterGroupSystem/<>c__DisplayClass_DestroyCritters
	System.Void WriteToDisplayClass(CritterGroupSystem/<>c__DisplayClass7_0& displayClass)
		Unity.Collections.NativeList`1<CritterGroupSystem/CritterDespawnData> destroyCritters = this.destroyCritters
		displayClass.entityManager = constant1
		System.Single deltaTime = this.deltaTime
		displayClass.destroyCritters = destroyCritters
		displayClass.deltaTime = deltaTime
		Unity.Collections.NativeList`1<Unity.Entities.Entity> destroyGroups = this.destroyGroups
		displayClass.destroyGroups = destroyGroups
		return



	Generated Pseudocode:

	Declaring Type: CritterGroupSystem/<>c__DisplayClass_DestroyCritters
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		CritterGroupSystem/<>c__DisplayClass_DestroyCritters/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_DynamicBuffer`1/Runtime<ProjectM.CritterDataBuffer> runtime_buffer = runtimes.runtime_buffer
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: CritterGroupSystem/<>c__DisplayClass_DestroyCritters
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, CritterGroupSystem/<>c__DisplayClass_DestroyCritters/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.CritterGroup critterGroup = .For(local5) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: CritterGroupSystem/<>c__DisplayClass_DestroyCritters
	System.Void ScheduleTimeInitialize(CritterGroupSystem componentSystem, CritterGroupSystem/<>c__DisplayClass7_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(CritterGroupSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass7_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: CritterGroupSystem/<>c__DisplayClass_DestroyCritters
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		CritterGroupSystem/<>c__DisplayClass_DestroyCritters/RunWithoutJobSystem_00000065$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: CritterGroupSystem/<>c__DisplayClass_DestroyCritters
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		CritterGroupSystem/<>c__DisplayClass_DestroyCritters <>c__DisplayClass_DestroyCritters = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<CritterGroupSystem/<>c__DisplayClass_DestroyCritters>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<CritterGroupSystem/<>c__DisplayClass_DestroyCritters>()
		return


