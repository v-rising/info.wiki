Type: <>c__DisplayClass_RegisterItems_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterItems_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.RegisterPrefab& registerPrefab)

		System.Boolean boolean = .HasComponent()

		if (boolean != False)

		    T item = .Item
		      = .
		      = .

		    if ( != 1)
		        System.Single local5 =  * this.maxStacksModifier
		    endif
            

		    if (this.bloodBoundEquipment != False)
                goto INSN_18078F072
            endif

		    if (item != 2)
                goto INSN_18078F072
            endif

		    if (item == 8)
                goto INSN_18078F072
            endif

		    INSN_18078F072:

		    if (this.teleportBoundItems != False)
                goto INSN_18078F094
            endif

		    if (this.teleportBoundItems >= False)
                goto INSN_18078F094
            endif

		    INSN_18078F094:

		    .set_Item()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterItems_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.GameDataSystem/<>c__DisplayClass60_0& displayClass)
		System.Single maxStacksModifier = displayClass.maxStacksModifier
		this.maxStacksModifier = maxStacksModifier
		System.Boolean bloodBoundEquipment = displayClass.bloodBoundEquipment
		this.bloodBoundEquipment = bloodBoundEquipment
		System.Boolean teleportBoundItems = displayClass.teleportBoundItems
		this.teleportBoundItems = teleportBoundItems
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterItems_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.GameDataSystem/<>c__DisplayClass60_0& displayClass)
		displayClass.maxStacksModifier = constant1
		System.Boolean bloodBoundEquipment = this.bloodBoundEquipment
		displayClass.bloodBoundEquipment = bloodBoundEquipment
		System.Boolean teleportBoundItems = this.teleportBoundItems
		displayClass.teleportBoundItems = teleportBoundItems
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterItems_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterItems_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterItems_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterItems_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.RegisterPrefab registerPrefab = runtimes.For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterItems_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.GameDataSystem componentSystem, ProjectM.GameDataSystem/<>c__DisplayClass60_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(GameDataSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass60_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ItemData> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.ItemData>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_ItemData_0 = constant9
		this._ComponentDataFromEntity_ItemData_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterItems_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterItems_LambdaJob0/ProjectM.RunWithoutJobSystem_00000B0D$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterItems_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterItems_LambdaJob0 <>c__DisplayClass_RegisterItems_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterItems_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterItems_LambdaJob0>()
		return


