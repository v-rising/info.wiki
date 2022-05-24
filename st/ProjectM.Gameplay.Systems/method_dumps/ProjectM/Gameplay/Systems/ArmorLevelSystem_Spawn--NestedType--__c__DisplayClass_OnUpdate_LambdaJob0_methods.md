Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.ArmorLevelSystem_Spawn/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.ArmorLevel& armorLevel, ProjectM.Buff& buff)

		System.Boolean boolean = this.HasComponent()

		if (boolean != False)

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 != False)

		        [instruction error - managed method being called is null]

		        if (boolean2 != False)
		            ProjectM.ModificationStructure modificationStruct = this.modificationStruct
		            Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = this.modificationStruct.ModificationReferences
		            System.Int32 1 = 1
		              = boolean2.
		              = boolean2.
		              = boolean2.
		              = boolean2.
		              = boolean2.
		              = boolean2.
		              = boolean2.
		              = boolean2.
		              = boolean2.
		              = boolean2.
		              = boolean2.
		              = boolean2.
		              = boolean2.

		            [instruction error - managed method being called is null]

		            Unity.Entities.DynamicBuffer`1<T> item = .Item
		            ulong local13 = 0
		            System.Int32 3 = 3

		            ProjectM.ModificationId modificationId = .ApplyModification()
		            armorLevel.ModificationId = modificationId
		            EntityCommandBufferSafe commandBuffer = this.commandBuffer

		            ProjectM.ControlledBy item2 = .Item

		            ProjectM.Gameplay.Systems.ArmorLevelSystem_Spawn.CreateEquipmentLevelChangedEvent()
		        endif
                
		    endif
            
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.ArmorLevelSystem_Spawn/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.ArmorLevelSystem_Spawn/<>c__DisplayClass2_0& displayClass)
		  = displayClass.
		this.getEquipmentLevel = constant1
		Unity.Entities.BufferFromEntity`1<ProjectM.FloatModificationBuffer> getArmorLevelModifications = displayClass.getArmorLevelModifications
		this. = 
		  = displayClass.
		this.getArmorLevelModifications = getArmorLevelModifications
		this. = 
		Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = displayClass.modificationStruct.ModificationReferences
		ProjectM.ModificationStructure modificationStruct = displayClass.modificationStruct
		this.modificationStruct = modificationStruct
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		this.modificationStruct.ModificationReferences = modificationReferences
		Unity.Entities.LookupCache m_Cache = displayClass.getControlledBy.m_Cache
		this.commandBuffer = commandBuffer
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ControlledBy> getControlledBy = displayClass.getControlledBy
		this.getControlledBy = getControlledBy
		this.getControlledBy.m_Cache = m_Cache
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.ArmorLevelSystem_Spawn/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.ArmorLevelSystem_Spawn/<>c__DisplayClass2_0& displayClass)
		  = this.
		displayClass.getEquipmentLevel = constant1
		Unity.Entities.BufferFromEntity`1<ProjectM.FloatModificationBuffer> getArmorLevelModifications = this.getArmorLevelModifications
		displayClass. = 
		  = this.
		displayClass.getArmorLevelModifications = getArmorLevelModifications
		displayClass. = 
		Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = this.modificationStruct.ModificationReferences
		ProjectM.ModificationStructure modificationStruct = this.modificationStruct
		displayClass.modificationStruct = modificationStruct
		EntityCommandBufferSafe commandBuffer = this.commandBuffer
		displayClass.modificationStruct.ModificationReferences = modificationReferences
		Unity.Entities.LookupCache m_Cache = this.getControlledBy.m_Cache
		displayClass.commandBuffer = commandBuffer
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ControlledBy> getControlledBy = this.getControlledBy
		displayClass.getControlledBy = getControlledBy
		displayClass.getControlledBy.m_Cache = m_Cache
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.ArmorLevelSystem_Spawn/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.ArmorLevelSystem_Spawn/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.ArmorLevelSystem_Spawn/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.ArmorLevelSystem_Spawn/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.ArmorLevel armorLevel = .For(local5) //(Int32 i)

		    ProjectM.Buff buff = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.ArmorLevelSystem_Spawn/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.ArmorLevelSystem_Spawn componentSystem, ProjectM.Gameplay.Systems.ArmorLevelSystem_Spawn/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ArmorLevelSystem_Spawn componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.ArmorLevelSystem_Spawn/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.ArmorLevelSystem_Spawn/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.Gameplay.Systems.RunWithoutJobSystem_000010AA$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.ArmorLevelSystem_Spawn/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.ArmorLevelSystem_Spawn/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.ArmorLevelSystem_Spawn/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.ArmorLevelSystem_Spawn/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


