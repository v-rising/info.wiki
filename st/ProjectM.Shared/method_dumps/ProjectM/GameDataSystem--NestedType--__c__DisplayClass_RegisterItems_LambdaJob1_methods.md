Type: <>c__DisplayClass_RegisterItems_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterItems_LambdaJob1
	System.Void OriginalLambdaBody(ProjectM.ItemData& itemData, ProjectM.RegisterPrefabEvent& registerEvent)
		System.Int32 maxStacks = itemData.MaxStacks

		if (maxStacks != 1)
		    itemData.MaxStacks = Math
		endif
        

		if (this.bloodBoundEquipment != False)
            goto INSN_18078F4AC
        endif

		if (itemData.ItemType != 2)
            goto INSN_18078F4AC
        endif
		ProjectM.ItemCategory itemCategory = itemData.ItemCategory

		if (itemCategory == constant19)
            goto INSN_18078F4AC
        endif
		itemData.ItemCategory = itemCategory

		INSN_18078F4AC:

		if (this.teleportBoundItems != False)
            goto INSN_18078F4C7
        endif
		ProjectM.ItemCategory itemCategory2 = itemData.ItemCategory

		if (this.teleportBoundItems >= False)
            goto INSN_18078F4C7
        endif
		itemData.ItemCategory = itemCategory2

		INSN_18078F4C7:
		System.Int32 maxStacks2 = itemData.MaxStacks
		ProjectM.ItemCategory itemCategory3 = itemData.ItemCategory

		.set_Item()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterItems_LambdaJob1
	System.Void ReadFromDisplayClass(ProjectM.GameDataSystem/<>c__DisplayClass60_0& displayClass)
		System.Single maxStacksModifier = displayClass.maxStacksModifier
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemHashLookupMap = displayClass.itemHashLookupMap
		this.maxStacksModifier = maxStacksModifier
		System.Boolean bloodBoundEquipment = displayClass.bloodBoundEquipment
		this.bloodBoundEquipment = bloodBoundEquipment
		System.Boolean teleportBoundItems = displayClass.teleportBoundItems
		this.teleportBoundItems = teleportBoundItems
		this.itemHashLookupMap = itemHashLookupMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterItems_LambdaJob1
	System.Void WriteToDisplayClass(ProjectM.GameDataSystem/<>c__DisplayClass60_0& displayClass)
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemHashLookupMap = this.itemHashLookupMap
		displayClass.maxStacksModifier = constant1
		System.Boolean bloodBoundEquipment = this.bloodBoundEquipment
		displayClass.bloodBoundEquipment = bloodBoundEquipment
		System.Boolean teleportBoundItems = this.teleportBoundItems
		displayClass.teleportBoundItems = teleportBoundItems
		displayClass.itemHashLookupMap = itemHashLookupMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterItems_LambdaJob1
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterItems_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterItems_LambdaJob1
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterItems_LambdaJob1/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.ItemData itemData = runtimes.For(local5) //(Int32 i)

		    ProjectM.RegisterPrefabEvent registerPrefabEvent = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterItems_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.GameDataSystem componentSystem, ProjectM.GameDataSystem/<>c__DisplayClass60_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(GameDataSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass60_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterItems_LambdaJob1
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterItems_LambdaJob1/ProjectM.RunWithoutJobSystem_00000B16$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterItems_LambdaJob1
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterItems_LambdaJob1 <>c__DisplayClass_RegisterItems_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterItems_LambdaJob1>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterItems_LambdaJob1>()
		return


