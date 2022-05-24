Type: <>c__DisplayClass_TryGetEquippableData_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.EquipServantItemFromInventorySystem/ProjectM.<>c__DisplayClass_TryGetEquippableData_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity e, ProjectM.ItemData& itemData, ProjectM.Equippable& c, ProjectM.EquippableData& c2, Unity.Entities.Prefab& prefab)
		ProjectM.PrefabGUID itemTypeGUID = itemData.ItemTypeGUID

		[instruction error - managed method being called is null]

		if ( != 0)
		    ulong local8 = 0

		    ..ctor()
		    this.eq = local8
		    this. = local8
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipServantItemFromInventorySystem/ProjectM.<>c__DisplayClass_TryGetEquippableData_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.EquipServantItemFromInventorySystem/<>c__DisplayClass5_0& displayClass)
		System.Nullable`1<ProjectM.EquippableData> nullable = displayClass.eq
		  = displayClass.
		this.equipmentId = constant1
		this.eq = nullable
		this. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipServantItemFromInventorySystem/ProjectM.<>c__DisplayClass_TryGetEquippableData_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.EquipServantItemFromInventorySystem/<>c__DisplayClass5_0& displayClass)
		System.Nullable`1<ProjectM.EquippableData> nullable = this.eq
		  = this.
		displayClass.equipmentId = constant1
		displayClass.eq = nullable
		displayClass. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipServantItemFromInventorySystem/ProjectM.<>c__DisplayClass_TryGetEquippableData_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.EquipServantItemFromInventorySystem/ProjectM.<>c__DisplayClass_TryGetEquippableData_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.Equippable> runtime_c = runtimes.runtime_c
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipServantItemFromInventorySystem/ProjectM.<>c__DisplayClass_TryGetEquippableData_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.EquipServantItemFromInventorySystem/ProjectM.<>c__DisplayClass_TryGetEquippableData_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.ItemData itemData = .For(local5) //(Int32 i)

		    ProjectM.Equippable equippable = .For(local5) //(Int32 i)

		    ProjectM.EquippableData equippableData = .For(local5) //(Int32 i)

		    Unity.Entities.Prefab prefab = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipServantItemFromInventorySystem/ProjectM.<>c__DisplayClass_TryGetEquippableData_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.EquipServantItemFromInventorySystem componentSystem, ProjectM.EquipServantItemFromInventorySystem/<>c__DisplayClass5_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(EquipServantItemFromInventorySystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass5_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipServantItemFromInventorySystem/ProjectM.<>c__DisplayClass_TryGetEquippableData_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.EquipServantItemFromInventorySystem/ProjectM.<>c__DisplayClass_TryGetEquippableData_LambdaJob0/ProjectM.RunWithoutJobSystem_00000CAB$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipServantItemFromInventorySystem/ProjectM.<>c__DisplayClass_TryGetEquippableData_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.EquipServantItemFromInventorySystem/ProjectM.<>c__DisplayClass_TryGetEquippableData_LambdaJob0 <>c__DisplayClass_TryGetEquippableData_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.EquipServantItemFromInventorySystem/ProjectM.<>c__DisplayClass_TryGetEquippableData_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.EquipServantItemFromInventorySystem/ProjectM.<>c__DisplayClass_TryGetEquippableData_LambdaJob0>()
		return


